---
name: performance-optimizer
description: Advanced performance tuning framework. Identifies N+1 queries, memory leaks, blocking I/O, and UI render bottlenecks. Replaces slow patterns with caching layers, parallelization, and memoization.
---

# Performance Optimizer Skill

Use this skill when a user reports application sluggishness, long load times, or explicitly requests optimization. This skill outlines a rigorous framework for isolating and eliminating latency bottlenecks across both backend and frontend layers.

## 1. The Bottleneck Hunt (Profiling)

Before optimizing anything, you must identify *why* it is slow. Never guess. Assume one of the following is the culprit:

- **The N+1 Query Problem**: Reading from a database inside a loop, or querying massive datasets on every single user interaction instead of relying on state/cache.
- **Blocking I/O**: Performing heavy synchronous operations (file parsing, cryptography, complex regex) on the main thread.
- **Network Waterfalls**: Awaiting `Promise A`, then awaiting `Promise B` when they do not depend on each other.
- **Over-rendering (Frontend)**: React components re-rendering because objects/arrays are defined inline, or massive DOM nodes rendering without virtualization.
- **Memory Leaks**: Storing tracking data, websockets, or event listeners in memory without a strict eviction (TTL/LRU) policy.

## 2. Backend Optimization Strategies

### Caching Layers (The Golden Rule)
If data doesn't change every second, do not read it from the database every second.
- Introduce an **LRU Cache** (Least Recently Used) with a strict TTL (Time to Live).
- Separate the "Read" path (from RAM) from the "Write" path (to DB).
- **Rule of Thumb**: For Discord bots or heavy API servers, user states, inventories, and configs should be read from an LRU cache and only invalidated on mutation.

### Parallelization
If operations are independent, use `Promise.all()` to run them concurrently.
- **Bad**:
  ```ts
  const user = await db.getUser(id);
  const items = await db.getItems(id);
  ```
- **Good**:
  ```ts
  const [user, items] = await Promise.all([db.getUser(id), db.getItems(id)]);
  ```

### Database Query Optimization
- Use specific `.select()` statements or narrow projections instead of pulling entire documents just to read one field.
- Limit queries (`.limit(5)`) when only checking for existence or a subset of data.

## 3. Frontend Optimization Strategies

### Memoization
- Wrap expensive calculations in `useMemo`.
- Wrap function props passed to child components in `useCallback` to prevent unnecessary re-renders.

### DOM & Asset Loading
- Lazy-load heavy components or routes using `React.lazy()` and `<Suspense>`.
- Never load massive unoptimized images. Use `loading="lazy"` and modern formats (WebP).

## Execution Protocol

When executing this skill:
1. **Analyze**: Ask the user exactly which feature feels slow, or scan the source code of the slow feature.
2. **Identify**: Explicitly name the bottleneck (e.g., "Found an N+1 Firestore read in the Wander event").
3. **Draft the Fix**: Propose the structural change (LRU Cache, Promise.all, memoization) to the user.
4. **Implement**: Apply the fix, ensuring you don't introduce race conditions or stale data (always implement Cache Invalidation!).
