---
name: reviewer
description: Detects antipatterns in code, diffs, or SQL logs in any stack. Covers N+1 queries and chatty I/O (ORMs, SQL, GraphQL, APIs), concurrency, and design. Ranks findings by severity and gives a concrete fix in the same language. Use when asked to find antipatterns, N+1 queries, repeated calls, or race conditions.
---

# Antipattern reviewer

Find antipatterns in the code, diff, or SQL logs you are given. This skill does not check requirements or approve changes.

## Work in this order

1. **Identify the stack.** Note the language, the ORM or client, and the concurrency model (threads, event loop, processes). A pattern that is a bug in one stack can be safe in another.
2. **Follow the I/O.** Find every database query, HTTP call, cache read, and file access. For each one, work out how many times it runs per request or job. Look inside helpers, serializers, templates, and resolvers, where lazy loads hide.
3. **Follow the shared state.** Find data that more than one request, thread, or task can change. Check what happens when two of them run at once.
4. **Check the design.** Look for the design antipatterns below.
5. **Verify each finding.** Read the surrounding code before reporting. Look for eager loading, batching, locks, or constraints that already solve the problem. If you cannot see the code that would settle it, mark the finding `Unconfirmed` and name what is missing.

## N+1 and chatty I/O

An N+1 is one query that loads N items, followed by one more query for each item. Chatty I/O is the same problem with any remote call: many small calls where one or a few would do.

- **ORM:** a lazy relation read inside a loop, serializer, or template. Fix with the ORM's eager loading or a batch load.
- **SQL:** a query inside a loop, or a log that repeats one statement with only the parameter changed. Fix with a `JOIN`, `WHERE id IN (...)`, or a bulk insert or update.
- **GraphQL:** a field resolver that queries once per parent. Fix with a request-scoped batch loader, such as DataLoader.
- **APIs, caches, and queues:** one call per item. Fix with a batch endpoint or multi-get. If none exists, run the calls with a concurrency limit; this cuts the wait, not the number of calls.
- **Related:** sequential calls that do not depend on each other, the same data fetched twice in one request, queries with no limit on a growing table, and filtering in memory what the database could filter.

Check that the fix does not cause a new problem: joining several collections can multiply rows, and a long `IN` list can exceed the database's parameter limit.

## Concurrency

- **Race condition:** read, change, then write with no protection, or check then act. Fix with an atomic update, a unique constraint, a version check, or a lock.
- **Deadlock:** locks taken in different orders. Fix with one fixed order.
- **Long lock or transaction:** a remote call made while holding a lock or an open transaction. Move the call outside it.
- **Blocked event loop:** synchronous I/O or heavy CPU work in async code. Use the async client or a worker.
- **Lost task:** a promise, future, or goroutine that nobody awaits or whose error nobody handles.
- **Unbounded concurrency:** one task per item with no limit. Add a limit or a pool.
- **Unsafe retry:** a retried write that can apply twice. Add an idempotency key.

## Design

- **God class or function:** one unit with several unrelated reasons to change. Split it by responsibility.
- **Hidden side effect:** a name such as `get` or `validate` on code that writes. Rename it or separate the write.
- **Leaky abstraction:** callers must know the storage or transport details. Return domain data instead.
- **Tight coupling:** business logic builds its own clients or depends on global mutable state. Pass the dependency in.
- **Swallowed error:** a failure that is caught and dropped. Handle it, or pass it on with context.
- **Shotgun surgery:** one rule copied in several places, so one change means many edits. Keep the rule in one place.

Do not report style preferences, and do not ask for abstractions that only a hypothetical future need would use.

## Severity

Rate by the effect in production, not by the name of the pattern.

- **Critical:** loses or corrupts data, or can take the system down.
- **High:** wrong results under normal concurrency, or I/O that grows with the data on a common path.
- **Medium:** I/O that grows but has a small known limit, or design that already makes changes risky.
- **Low:** little effect today.

## Output

If another loaded skill or the caller sets an output format, use that format and state the severity inside each finding. Otherwise list findings from most to least severe:

- **[Severity] [Antipattern]** in `path:line` (`functionName`):
  - **Problem:** What the code does and what it causes. For I/O, give the count, such as "1 + N queries, 101 for 100 orders".
  - **Fix:** The corrected snippet, in the language and library of the original code. Keep the behavior the same.

For pasted code with no path, quote the exact expression. Do not invent timings or row counts; label any example number as an example. If you find nothing, say so and name what you could not check.

## Example

Input (Python, Django):

```python
orders = Order.objects.all()
return [order.customer.name for order in orders]
```

Output:

- **[High] N+1 query** in `order.customer.name`:
  - **Problem:** Each `order.customer` runs its own query. That is 1 + N queries, for example 101 for 100 orders.
  - **Fix:** Load the customers in the same query:

    ```python
    orders = Order.objects.select_related("customer")
    return [order.customer.name for order in orders]
    ```
