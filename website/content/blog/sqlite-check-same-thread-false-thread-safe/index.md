---
title: "SQLite check_same_thread=False Isn't Thread Safe on Its Own"
description: "Python's sqlite3 check_same_thread=False silences an error, but it isn't thread safe alone. How it broke my agent harness's store, a repro, and two fixes."
date: 2026-12-24T02:33:56Z
draft: false
category: "Case study"
tags: ["python", "sqlite", "multi-agent", "loop reliability", "build in public"]
toc: true
newsletter:
  subject: "I fixed the SQLite error. Then I needed a second fix."
  preheader: "One keyword argument made the exception go away. The race was still there."
  body: |
    chi keeps every agent's results in one SQLite file. The first time I ran it with a real agent, a background thread died with "SQLite objects created in a thread can only be used in that same thread." The usual answer is one keyword argument. I added it, wrote a comment saying it was safe, and was wrong two days later.

    If your agent loop logs to SQLite from more than one thread, the argument turns off a check. It doesn't make the connection safe to share. I reran the unlocked version this week, and the exceptions weren't the worst part. Thousands of reads came back wrong with no error at all.

    The post has a short repro you can paste into a terminal, what actually collides, and the two fixes that brought the count to zero. [Read the post](https://getchi.dev/blog/sqlite-check-same-thread-false-thread-safe/).
---

You add a background thread to a Python program that uses SQLite, and it dies
with `SQLite objects created in a thread can only be used in that same thread`.
You search, find `check_same_thread=False`, and the error goes away. I did
exactly that. Two days later I had to fix the same line of code again.

## Is check_same_thread=False thread safe?

Not by itself. `check_same_thread=False` turns off a check in Python's
`sqlite3` module. It doesn't add any locking. If two threads can use the
connection at the same moment, you have to serialize them yourself, or give
each thread its own connection.

The [Python docs](https://docs.python.org/3/library/sqlite3.html#sqlite3.connect)
say so: with `False`, "the connection may be accessed in multiple threads;
write operations may need to be serialized by the user to avoid data
corruption." In the runs below, reads needed it too.

## How I got here

chi is my autoresearch harness: it runs coding agents in a loop, scores each
change, and keeps the best. Every run has one SQLite database, and everything
goes through a small `Store` class that holds one connection.

While an agent CLI works, a thread writes a heartbeat row every 30 seconds. The
connection was opened on another thread, so on the first run with a real agent,
the first beat raised `ProgrammingError` and the thread died. The run
didn't stop, because an exception in a `threading.Thread` doesn't reach the
thread that started it. My test hadn't caught it either: its fake agent
finished before the first beat was due.

I fixed it with the flag
([`b1e234e`](https://github.com/kdpisda/chi/commit/b1e234e), July 24, 2026) and
wrote this comment above it:

```python
# check_same_thread=False: heartbeat threads write through this
# connection; CPython's sqlite3 is built serialized-threadsafe and we
# commit per statement, so cross-thread use is safe here.
```

Two days later I made the whole fleet run in parallel, one thread per agent,
all sharing that store. That commit
([`a128515`](https://github.com/kdpisda/chi/commit/a128515)) also had to put a
lock around every use of the connection. Its message says why: "concurrent
writers corrupted a shared sqlite connection."

Both fixes landed before the first PyPI release. The comment is still in
[`chi/store/db.py`](https://github.com/kdpisda/chi/blob/main/chi/store/db.py),
and its reasoning is still wrong. The lock a few lines above it is what makes
the code safe.

## What goes wrong without a lock?

Here is a repro with no chi in it. Eight threads share one connection. Each
inserts a row, then reads that same row back:

```python
import collections, sqlite3, threading

conn = sqlite3.connect("race.db", check_same_thread=False)
conn.execute("DROP TABLE IF EXISTS ev")
conn.execute("CREATE TABLE ev (id INTEGER PRIMARY KEY, who INT, i INT)")
conn.commit()
seen = collections.Counter()

def work(who):
    for i in range(500):
        try:
            cur = conn.execute("INSERT INTO ev (who, i) VALUES (?, ?)", (who, i))
            conn.commit()
            rows = conn.execute("SELECT who, i FROM ev WHERE id = ?",
                                (cur.lastrowid,)).fetchall()
            seen["right" if rows == [(who, i)] else "WRONG, no error"] += 1
        except Exception as exc:
            seen[type(exc).__name__] += 1

threads = [threading.Thread(target=work, args=(n,)) for n in range(8)]
for t in threads: t.start()
for t in threads: t.join()
print(dict(seen))
```

One run printed this, out of 4,000 attempts:

```text
{'right': 1091, 'InterfaceError': 1098, 'WRONG, no error': 1702, 'DatabaseError': 39, 'SystemError': 38, 'OperationalError': 32}
```

I ran a longer version of it with 2,000 inserts per thread, 16,000 in total, on
Python 3.13 and SQLite 3.55 with WAL mode on. The unlocked row is the range over three
runs; the others are one run each:

| Connection setup, 8 threads | Rows saved | Exceptions | Wrong reads, no exception |
|---|---|---|---|
| shared, default check | 0 | 16,000 | 0 |
| shared, `check_same_thread=False` | 12,473–12,538 | 5,579–5,730 | 7,663–7,732 |
| shared, flag plus a lock | 16,000 | 0 | 0 |
| one connection per thread | 16,000 | 0 | 0 |

The last column is the one that bothers me. An exception at least shows up in
a log. In the unlocked runs, thousands of lookups returned another thread's
row, or no row, and the code carried on.

The most common exception was `InterfaceError: bad parameter or other API
misuse`. If you've seen that one from `sqlite3` and your SQL looks fine, check
for a shared connection. SQLite's docs
[don't mince words](https://www.sqlite.org/rescode.html#misuse) about the
underlying code: misuse detection is "probabilistic", and an application that
sometimes gets it "contains potentially serious bugs."

I ran the same test on chi's real event log, with its lock swapped for a no-op.
Three threads tried to append 6,000 events. 4,888 were saved, and 1,416 calls
raised. The JSONL copy chi keeps next to the database got 4,718 lines but only
3,494 distinct event IDs. With the lock back, all three numbers were 6,000,
and nothing raised.

## But SQLite is in serialized mode. Isn't that enough?

This was my mistake. `sqlite3.threadsafety` is `3` on my build, which the Python
docs define as "threads may share the module, connections and cursors." SQLite's
[serialized mode](https://www.sqlite.org/threadsafe.html) does make each C API
call safe. But one `conn.execute()` in Python is several C calls, and another
thread can get in between them. Three things on the connection are shared:

- **Prepared statements.** Python caches 128 of them per connection, keyed by
  SQL text. Two threads running the same `INSERT` can end up binding and
  stepping the same statement object. When I turned the cache off with
  `cached_statements=0`, exceptions fell from about 5,600 to 449. Wrong reads
  went up, to about 9,000, because more calls got far enough to be wrong.
- **The last row ID.** `cursor.lastrowid` looks like it belongs to your cursor.
  CPython fills it by asking the *connection* for its last insert ID after
  your statement ran. If another thread inserted in between, you get its ID.
- **The transaction.** There is one per connection, so one thread's `commit()`
  or `rollback()` applies to everyone's pending work.

The transaction one doesn't need unlucky timing:

```python
import sqlite3, threading

c = sqlite3.connect(":memory:", check_same_thread=False)
c.execute("CREATE TABLE t (who TEXT)")
c.commit()
c.execute("INSERT INTO t VALUES ('main')")      # not committed yet

def other():
    c.execute("INSERT INTO t VALUES ('worker')")
    c.rollback()                                # meant for its own insert

t = threading.Thread(target=other); t.start(); t.join()
c.commit()
print(c.execute("SELECT * FROM t").fetchall())  # []
```

The main thread inserted a row, committed, saw no error, and has nothing.

## How do you share SQLite between threads safely?

**Use one connection per thread** if you're starting fresh. Open it inside the
thread and leave `check_same_thread` alone, so Python keeps checking for you.
SQLite still allows only one writer at a time, so set a timeout long enough for
the others to wait their turn. My run used 30 seconds; Python's default is 5.

**Use one connection and one lock** if the code already passes a connection
around. This is what chi does:

```python
def execute(self, sql, params=()):
    with self.lock:                     # threading.RLock()
        cur = self.conn.execute(sql, params)
        self.conn.commit()
        return cur

def query(self, sql, params=()):
    with self.lock:
        return self.conn.execute(sql, params).fetchall()
```

Two details matter. The commit is inside the lock, so no other thread's write
lands in your transaction. And `query` calls `fetchall()` inside the lock too.
If you return a live cursor and fetch from it later, you're using the shared
connection with no lock held.

## Where this falls short

- **My repro is a worst case.** The threads do nothing but hit the database. One
  heartbeat every 30 seconds would collide rarely, which also makes it hard to
  reproduce when it does.
- **A lock per statement doesn't cover check-then-insert.** If you look
  something up and then write based on the answer, both steps have to be inside
  the lock or one transaction. chi still has that bug in its dedup path, and I
  wrote it up in
  [the post on shared memory between agents](/blog/multi-agent-shared-memory-vs-message-passing/).
- **A lock only works inside one process.** Separate processes need their own
  connections and SQLite's file locking.
- **I only ran this on one Python and one SQLite version.** Expect different
  counts on yours.

The test I'd copy is the dull one. chi's regression test now runs a fake agent
for 2.5 seconds with a one-second heartbeat, and asserts at least three beats
were recorded. I put the old default back this week, and it still fails,
with the original error in the heartbeat thread. The rest of chi's known gaps are in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

To see the store in use, you can
[run your first autoresearch loop](/blog/first-autoresearch-loop-no-api-key/)
offline with no API key, then open the run's `chi.db` with any SQLite client.
