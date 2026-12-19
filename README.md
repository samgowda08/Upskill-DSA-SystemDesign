# DSA and system design daily

**Live site:** https://samgowda08.github.io/Upskill-DSA-SystemDesign/

A 30-day interview prep plan: one Java DSA pattern and one system design concept each day, laid out as a metro line where every station is a day.

Each day has:

- a short lesson and a copyable Java template, with its time and space complexity
- 3–4 LeetCode practice problems to tick off
- quick quizzes with explanations for both topics
- a notes box and a "Mark day complete" button

The page works out today's day from your start date. Progress is saved in your browser (localStorage), so use the same browser and address each day.

## Run it locally

Everything lives in one file, `index.html`. Open it in a browser, or serve it so your progress is kept under a stable address:

```
node serve.js
```

Then open http://127.0.0.1:5500/

## The 30 days

| Week | DSA in Java | System design |
|---|---|---|
| 1 · Arrays and hashing | Two pointers, sliding window, HashMap, prefix sums, strings, binary search, sorting | Scalability, estimation, load balancers, caching, CDNs, SQL vs NoSQL, indexing |
| 2 · Linear structures | Linked lists, monotonic stack, queues and deques, backtracking, heaps, intervals, bit manipulation | Replication, sharding, consistent hashing, CAP, message queues and Kafka, rate limiting, API design |
| 3 · Trees and graphs | Tree traversals, BSTs, tries, BFS, DFS, topological sort, union-find | Monolith vs microservices, transactions, typeahead, unique IDs, URL shortener, distributed locks, retries and sagas |
| 4 · DP, greedy and Java | Dijkstra, 1D and 2D DP, knapsack, greedy, LRU cache, Java concurrency, binary search on the answer, Kadane | Notifications, news feed, chat, parking lot design, SOLID, design patterns, distributed cache, video streaming, ride hailing |
