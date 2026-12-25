# SDE 2 Interview Preparation Plan

#tags: #dsa #systemdesign #lld #hld #interview-prep #tracker

## Goal and operating rules

Prepare for SDE 2 backend interviews with deliberate practice across DSA, LLD, HLD, resume/project discussions, and core CS. Prior notes are a catalogue of past practice, **not evidence of current mastery**. Every topic starts as unverified and is assessed through recall and fresh solving.

- Daily target: **2 DSA problems (Medium/Hard)** plus **1 LLD or HLD prompt**.
- Use Java for interview DSA solutions unless a prompt explicitly calls for another language.
- For each DSA problem: clarify constraints, state a brute-force baseline, derive the optimized approach, analyze time/space, code, test edge cases, and explain aloud. Start without reading the existing solution.
- A prior vault note means “available for spaced review,” not “done.” Mark complete only after solving/explaining without relying on the note; record hints, time, and confidence.
- At the 9:00 PM IST check-in, report `done`, `partial`, or `not started` for each task, plus blockers and confidence. If no update arrives before the next morning, mark the day unreported and carry its unfinished tasks forward. Do not silently mark work complete.
- To avoid an unbounded backlog, the morning plan prioritizes carried work; new tasks resume after the carryover is cleared or explicitly rescheduled with the user.
- Revisit completed topics after 1, 3, and 7 days; lower the priority only after successful unaided recall.

## Resume-specific preparation

Build crisp STAR-style stories and technical deep dives for:

1. Redis Streams task execution: producers, consumer groups, retries/failure recovery, 12,000 tasks/min on a 2 GB pod, scaling and bottlenecks.
2. Multi-tenancy and database separation: tenant isolation, onboarding, migrations, operational trade-offs.
3. DB-layer AES-256 PII encryption: key management, rotation, nonce/IV handling, access control, query/index implications, threat model.
4. ZSTD dictionary compression: workload fit, dictionary lifecycle, CPU/latency/storage trade-offs, measured 30–40% reduction.
5. Rules and Approval DSLs: grammar/model, evaluation, extensibility, validation, safety, workflow semantics.
6. Gateway error mapping and recovery: retry/reroute/webhook decisions, idempotency, failure modes, reported 10% SR improvement and attribution.
7. Payment provider integrations, accounts payable, virtual cards, integrity verification, and cross-product IAM: architecture, consistency, security, and ownership boundaries.
8. Leadership/behavioral: a difficult incident, disagreement, trade-off, missed expectation, mentoring/collaboration, and measurable impact. Substantiate every metric and distinguish personal contribution from team outcomes.

## 12-week curriculum (adapt pace to check-ins)

| Weeks | DSA focus | Design / other focus |
|---|---|---|
| 1–2 | Arrays, hashing, two pointers, sliding window, binary search, intervals | LLD foundations: OOP, SOLID, composition, UML, APIs; parking lot and rate limiter |
| 3–4 | Linked lists, stacks/queues, heaps, trees/BST, tries | LLD: cache/LRU, elevator, booking/workflow; concurrency, synchronization, Java collections |
| 5–6 | Graph traversal, topological sort, union-find, shortest paths, backtracking/greedy | HLD foundations: requirements, capacity estimates, APIs, schema, partitioning; URL shortener and notification service |
| 7–8 | DP (1D/2D, knapsack, sequence/string), monotonic stack, mixed review | HLD: feeds, chat, payments/ledger, caching, queues, consistency, sharding, reliability |
| 9–10 | Timed mixed Medium/Hard sets; revisit weak patterns | Mock LLD/HLD interviews; Redis, Kafka/queues, SQL/indexing/transactions, networking, OS/concurrency |
| 11–12 | Company-style timed rounds, error-log revision, spaced repetition | Full interview loops; resume deep-dives, behavioral stories, negotiation/job-search readiness |

Keep the daily design question alternating between LLD and HLD by default, while giving extra practice to the weaker area discovered in mocks. Reserve one weekly session for a mock interview/review rather than adding a fourth daily deliverable.

## Day 1 — 2026-10-16 (baseline; nothing presumed mastered)

- [ ] DSA Medium — [[Longest Substring Without Repeating Characters]]: solve unaided; explain the sliding-window invariant and complexity.
- [ ] DSA Hard — [[Trapping Rainwater]]: compare two pointers with prefix/suffix maxima; test edge cases and explain the invariant.
- [ ] LLD — Design a parking lot: requirements, entities, interfaces, allocation strategy, concurrency, extensibility, and tests.
- [ ] Resume drill — prepare a 2-minute overview of the Redis Streams system and list assumptions/metrics to validate.

## Rolling tracker

| Date (IST) | Task | Status | Time / confidence | Blocker, mistake, or next review |
|---|---|---|---|---|
| 2026-10-16 | Longest Substring Without Repeating Characters | Not started | — | — |
| 2026-10-16 | Trapping Rainwater | Not started | — | — |
| 2026-10-16 | Parking Lot LLD | Not started | — | — |
| 2026-10-16 | Redis Streams resume drill | Not started | — | — |

## Weekly review checklist

- [ ] Count completed, partial, carried, and skipped tasks; identify the reason for each miss without assuming mastery.
- [ ] Pick the three weakest patterns/design areas from evidence and schedule them for focused review.
- [ ] Complete one timed DSA mock and one LLD/HLD mock or equivalent aloud walkthrough.
- [ ] Refine one resume story with concrete scope, personal ownership, trade-offs, and defensible metrics.
- [ ] Adjust the next week's mix based on performance and available time.

## Existing vault material to revisit

- [[Graph Algorithms]] and [[DSA Revision Dashboard]] are useful starting points, not a completed-topic checklist.
- DSA questions are catalogued in `Knowledge/DSA/Questions/`; revisit selected notes only after an unaided attempt.
- Existing design plans: [[LLD_SDE2_Study_Plan]], [[HLD_SDE2_Study_Plan]], [[HLD-System-Design-Study-Map]], [[UML Class Diagrams]], [[Redis Internals & Use Cases]], [[Caching]], and [[Message Queue]].
- The resume's payment, security, database, and distributed-systems examples should drive project-specific follow-ups alongside these general topics.

## Automation contract

- Morning post: publish the day's two Medium/Hard DSA tasks, one design prompt, and any carryover; include links to this tracker.
- Night post: request a concise status update for each item and any blockers.
- Update this note based only on explicit user check-ins or clear evidence from the check-in channel. When no check-in has arrived by the next morning, mark remaining items `Deferred — no update` and carry them forward.
- All scheduled times are Asia/Kolkata (IST). Current proposed cadence: 8:00 AM and 9:00 PM daily.

## Job search and company-specific preparation

- Search active India-based or Remote-India roles at SDE 2 / Backend Engineer II / mid-level backend/platform levels that match my payment infrastructure, distributed systems, Redis Streams, database, security, APIs, Java/Haskell experience (roughly 3–6 years).
- Hard compensation floor: **₹40 lakh annual base pay**, excluding bonus, equity, joining bonus, and other variable pay. If the job description omits salary, research role-, level-, and India-location-specific base pay from credible sources. Keep base and total compensation separate; include a researched estimate only when evidence supports the floor, state confidence and cite sources. Exclude roles where base pay cannot be verified as meeting the floor.
- Post only currently open, not previously posted roles in Discord `#jobs`; assign each a stable ID (`JOB-YYYYMMDD-NN`) and include employer application link, role/location, experience fit, base-pay evidence, and sources.
- To mark one for follow-up, reply in `#jobs` with `Interested: JOB-...` (include the exact ID). Research interview reports/questions for that company and role, cite sources, label anecdotal candidate reports as such, and add targeted practice items to the company-specific queue below.
- The morning planner should incorporate active company-specific questions into the existing daily workload, replacing or adapting tasks rather than adding an unbounded extra load.

### Interested-job interview prep queue

| Job ID | Company / role | Research date | Reported question themes (with sources) | Prep status |
|---|---|---|---|---|
| JOB-20261102-01 | Amazon — SDE II, Amazon Business Operations | Hyderabad, India | Candidate follow-up research complete: anecdotal reports describe DSA, LLD/HLD and Leadership Principles rounds; commonly repeated prompts include Course Schedule II, Design a Rate Limiter, Find Median from Data Stream, Amazon Locker, and Number of Islands.[3] | Scheduled — 2026-12-25 (Course Schedule II + rate-limiter HLD) |


| — | — | — | — | — |
### Posted job IDs

| Job ID | Company / role | Location | Base-pay evidence and confidence | Posting date | Status |
|---|---|---|---|---|---|
| JOB-20261222-01 | Amazon — SDE II, Amazon Business Operations | Hyderabad, India | Current official posting; 3+ years and backend/system-design fit.[1] JD omits salary. Role-level base evidence: 100 Amazon SDE II reports show ₹44.0 LPA median base; separate detailed report specifies ₹44 LPA base and itemizes sign-on/RSUs separately.[2] Candidate-reported/aggregated, not guaranteed for this team; medium confidence. | 2026-12-22 00:08 IST | Ready for nightly post |

### Leads collected during the day (pending nightly digest)

Collect verified, qualifying openings here as they are found; the 11:59 PM IST scout rechecks availability, deduplicates, posts new qualifying leads to `#jobs`, then changes their status to `Posted`.

| Job ID | Company / role | Location | Application URL | Base-pay evidence, source, confidence | Collected (IST) | Status |\n
|---|---|---|---|---|---|---|
| JOB-20261025-01 | Atlassian — Backend Software Engineer, II | Bengaluru or Remote-India | https://wac-cdn.atlassian.com/company/careers/details/25540 | Posting requires 4+ years backend, REST microservices, modern OOP language and database experience. Estimated base ₹45–50 LPA (medium confidence): Glassdoor Bengaluru SDE II base average ₹45 LPA, recent 4–6 YOE reports ₹46L and ₹52L; interviewexperiences.in Atlassian P40/SDE2 Bangalore page reports median base ₹46 LPA (9 reports). Excludes bonus/equity. Salary sources: https://www.glassdoor.co.in/Salary/Atlassian-Software-Development-Engineer-SDE-II-Bengaluru-Salaries-E115699_DAO.htm?filter.jobTitleExact=Software+Development+Engineer+%28SDE%29+II&selectedLocationString=C%2C2940587 ; https://interviewexperiences.in/company/atlassian/salary | 2026-10-25 13:00 IST | Pending nightly digest |
| JOB-20261019-01 | Amazon — Software Development Engineer II (Amazon Business pricing platform) | Hyderabad, India | https://www.amazon.jobs/applicant/jobs/10555781/apply | Posting requires 3+ years and backend software development; Java and distributed-systems experience align. Estimated base ₹41–49 LPA: Levels.fyi SDE II Hyderabad average base ₹48.56 LPA; Glassdoor Hyderabad SDE-2 base submissions include ₹41 LPA for 4–6 years [2][3]. Employer posting omits salary; medium confidence. Salary sources: [2] https://www.levels.fyi/companies/amazon/salaries/software-engineer/levels/sde-ii/locations/greater-hyderabad-area ; [3] https://www.glassdoor.co.in/Salary/Amazon-SDE-2-Hyderabad-India-Salaries-E6036_DAO.htm?filter.jobTitleExact=SDE-2&selectedLocationString=M%2C1076 | 2026-10-19 13:04 IST | Pending nightly digest |
| JOB-20261102-01 | Amazon — Software Development Engineer II (Amazon Business Operations) | Hyderabad, India | https://www.amazon.jobs/en/jobs/10556331/sde-ii-amazon-business-operations | Active official SDE II posting, posted 2026-09-22 and updated recently; 3+ years and backend/system design experience align. JD omits salary. Hyderabad SDE II base benchmark is about ₹49.1 LPA; two candidate-submitted offer reports provide corroborating but anecdotal evidence above ₹40 LPA. Confidence: medium.[19][6][7][13] | 2026-11-02 00:00 IST | Ready for nightly post |
| JOB-20261114-01 | Navi — SDE II Backend | Bengaluru, India | https://jobs.weekday.works/navi-sde-ii---backend-%28l6%29 | Role listing active on 2026-11-14; Bengaluru SDE-II estimates from Weekday and Glassdoor support a ₹40+ LPA base (not total compensation); employer JD salary omitted. Confidence: low-to-medium; salary aggregators are estimates, nightly scout should recheck. Salary evidence: https://www.weekday.works/salary/what-salary-does-navi-pay/sde-2 ; https://www.glassdoor.co.in/Salary/Navi-SDE-2-Bengaluru-Salaries-E3291445_DAO.htm?filter.jobTitleExact=SDE-2&selectedLocationString=C%2C2940587 | 2026-11-14 09:03 IST | Pending nightly digest |
| JOB-20261128-01 | Triomics — SDE 2 Backend | Bengaluru, India | https://www.glassdoor.co.in/job-listing/sde-2-backend-triomics-pinnacleu-hr-JV_IC2940587_KO0,22_KE23,35.htm?jl=1010109722265 | Listing states employer-provided annual base range ₹40L–₹60L and 3–5 years backend experience. Confidence: medium; primary listing range, not independently corroborated. Salary source: https://www.glassdoor.co.in/job-listing/sde-2-backend-triomics-pinnacleu-hr-JV_IC2940587_KO0,22_KE23,35.htm?jl=1010109722265 | 2026-11-28 17:00 IST | Pending nightly digest |\n| JOB-20261123-01 | Amazon — Software Dev Engineer II, Finance Technology | Hyderabad, India | https://amazon.jobs/en/jobs/10599171/software-dev-engineer-ii-finance-technology | Official active posting (updated 2 days ago); requires 3+ years modern-language programming and system architecture/reliability/scaling experience. JD omits salary. Estimated base ≥₹40 LPA: Levels.fyi reports Hyderabad Amazon SDE II average base ₹4,779,708/year (2026); Glassdoor Hyderabad SDE-2 base range ₹40–45 LPA. Both are level/location salary benchmarks, not a guarantee for this team/offer. Confidence: medium. Salary sources: https://www.levels.fyi/companies/amazon/salaries/software-engineer/levels/sde-ii/locations/greater-hyderabad-area ; https://www.glassdoor.co.in/Salary/Amazon-SDE-2-Hyder%C4%81b%C4%81d-Salaries-E6036_DAO.htm?filter.jobTitleExact=SDE-2&selectedLocationString=C%2C2865319 | 2026-11-23 09:00 IST | Pending nightly digest |
| JOB-20261208-01 | Amazon — Software Development Engineer II, Selling Partner Promotions | Bengaluru, India | https://www.amazon.jobs/applicant/jobs/10620766/apply | Official listing is currently active; Bengaluru; requires 3+ years professional software development and 2+ years system design/architecture.[6] JD omits salary. Estimated base clears ₹40 LPA: Levels.fyi reports ₹49.30 LPA Amazon SDE II/L5 Greater Bengaluru average base (2026); Glassdoor Bengaluru SDE-2 page shows a ₹41.0 LPA average base (271 submissions; updated 2026-11-05), while another header on that same page says ₹45.0 LPA; treating ₹41.0 as the conservative corroborating figure. Excludes stock/bonus; these are aggregated benchmarks, not guaranteed offer values.[3][4] Confidence: medium. Salary sources: https://www.levels.fyi/companies/amazon/salaries/software-engineer/levels/sde-ii/locations/greater-bengaluru ; https://www.glassdoor.co.in/Salary/Amazon-SDE-2-Bangalore-India-Salaries-E6036_DAO.htm?filter.jobTitleExact=SDE-2&selectedLocationString=M%2C1091 | 2026-12-08 17:08 IST | Pending nightly digest |\n| JOB-20261213-01 | Amazon — Software Development Engineer II, Amazon Pay | Bengaluru, India | https://www.amazon.jobs/en/jobs/10594189/software-development-engineer-ii-amazon-pay | Official listing posted 2026-11-02 and refreshed within 21 days; 2+ years experience, backend software lifecycle, reliability/scaling; strong profile fit. JD omits pay. Estimated base ₹49.0 LPA (medium confidence): Levels.fyi reports ₹49.01 LPA Bengaluru SDE II base; Glassdoor estimates ₹57.6 LPA average SDE II base and shows 4–6 YOE reports, one ₹45L base-only. These are benchmarks, not a guaranteed team offer. Salary sources: https://www.levels.fyi/companies/amazon/salaries/software-engineer/levels/sde-ii/locations/greater-bengaluru ; https://www.glassdoor.co.in/Salary/Amazon-Development-Centre-Software-Development-Engineer-SDE-II-Bengaluru-Salaries-E7631848_DAO.htm?filter.jobTitleExact=Software+Development+Engineer+%28SDE%29+II&selectedLocationString=C%2C2940587 | 2026-12-13 21:00 IST | Pending nightly digest |

| JOB-20261218-01 | Amazon — SDE II, Global Trade Foundations | Bengaluru, India | https://amazon.jobs/en/jobs/10596188/sde-ii-global-trade-foundations | Official posting requires 3+ years and software design/development; role matches backend/distributed-systems profile. JD omits salary. Estimated Bengaluru SDE II base ₹40+ LPA: Levels.fyi reports Amazon SDE II Bengaluru average base ₹49.43 LPA; Glassdoor reports ₹42 LPA average base for India SDE-2 and a Bengaluru 4–6 YOE submission showing ₹42 LPA base plus ₹16 LPA additional pay. These are aggregated estimates/reports, not a guaranteed team offer. Confidence: medium. Salary sources: https://www.levels.fyi/companies/amazon/salaries/software-engineer/levels/sde-ii/locations/greater-bengaluru ; https://www.glassdoor.co.in/Salary/Amazon-SDE-2-Bangalore-India-Salaries-E6036_DAO.htm?filter.jobTitleExact=SDE-2&selectedLocationString=M%2C1091 | 2026-12-18 09:02 IST | Pending nightly digest |
| JOB-20261223-01 | Amazon — SDE II, Seller Fulfillment Technology (International FBA Team) | Bengaluru, India | https://www.amazon.jobs/applicant/jobs/10612729/apply | Official Amazon posting is active and lists Bengaluru; experience: role is SDE II, distributed systems; JD omits salary. Estimated base clears ₹40 LPA (medium confidence): Levels.fyi Amazon SDE II Greater Bengaluru average base ₹49.30 LPA; Glassdoor Amazon Bengaluru SDE-2 average base ₹41.0 LPA. These are role/location benchmarks, not guaranteed offer values; bonus/equity excluded. Salary sources: https://www.levels.fyi/companies/amazon/salaries/software-engineer/levels/sde-ii/locations/greater-bengaluru ; https://www.glassdoor.co.in/Salary/Amazon-SDE-2-Bangalore-India-Salaries-E6036_DAO.htm?filter.jobTitleExact=SDE-2&selectedLocationString=M%2C1091 | 2026-12-23 09:00 IST | Pending nightly digest |
## Day 2 — 2026-11-11 (carryover; no status update received)

Prior assigned work remains `Deferred — no update`; no completion or mastery is inferred. Carryover-only day to keep the backlog bounded. Work unaided in Java; state invariant, complexity, edge cases, and log time/confidence/errors.

- [ ] DSA Medium — [[Longest Substring Without Repeating Characters]] (carryover): sliding-window invariant, complexity, and edge cases.
- [ ] DSA Hard — [[Trapping Rainwater]] (carryover): derive the two-pointer invariant and compare with prefix/suffix maxima.
- [ ] LLD — Parking lot (carryover): entities/interfaces, allocation, concurrency, extensibility, and tests.
- [ ] Resume — Redis Streams (carryover): 2-minute system overview; validate assumptions and reported metrics.

Encouragement: A clean unaided attempt today is progress; capture the exact point where you get stuck.

| 2026-11-11 | Longest Substring Without Repeating Characters (carryover) | Deferred — no update | — | Reattempt unaided; log errors/confidence |
| 2026-11-11 | Trapping Rainwater (carryover) | Deferred — no update | — | Reattempt unaided; log errors/confidence |
| 2026-11-11 | Parking Lot LLD (carryover) | Deferred — no update | — | Reattempt; capture design trade-offs |
| 2026-11-11 | Redis Streams resume drill (carryover) | Deferred — no update | — | Reattempt; validate assumptions/metrics |


## Day 3 — 2026-11-22 (carryover; no status update received)

The 2026-11-11 carryover remains unfinished: no explicit check-in was found. Keep today bounded and start with unaided attempts; do not infer mastery. The interested-job interview prep queue is empty.

- [ ] DSA Medium — [[Longest Substring Without Repeating Characters]] (carryover): derive sliding-window invariant, implement in Java, and test duplicate/boundary cases.
- [ ] DSA Hard — [[Trapping Rainwater]] (carryover): derive the two-pointer invariant; compare with prefix/suffix maxima and test edge cases.
- [ ] LLD — Parking lot (carryover): define core entities/interfaces, allocation and concurrency strategy, extensibility, and tests.
- [ ] Weekly resume drill — Redis Streams (carryover): give a 2-minute overview; identify assumptions and substantiate metrics.

Encouragement: Focus on one clear invariant at a time; an honest error log makes the next attempt stronger.

| 2026-11-22 | Longest Substring Without Repeating Characters (carryover) | Deferred — no update | — | Unaided attempt; log mistakes, confidence, and next review |
| 2026-11-22 | Trapping Rainwater (carryover) | Deferred — no update | — | Unaided attempt; log mistakes, confidence, and next review |
| 2026-11-22 | Parking Lot LLD (carryover) | Deferred — no update | — | Reattempt; capture design trade-offs |
| 2026-11-22 | Redis Streams resume drill (carryover) | Deferred — no update | — | Validate assumptions/metrics; weekly resume item |


## Day 4 — 2026-11-28 (carryover; no explicit status update)

The 2026-11-22 work remains unverified: no explicit user status update was found. The 2026-11-27 planner reported no tasks dated that day, so nothing new is carried from yesterday. Keep today's list bounded to the existing carryover; the company-specific interview queue is empty. Start each problem unaided in Java, and record invariant, complexity, edge cases, time, confidence, and errors.

- [ ] DSA Medium — [[Longest Substring Without Repeating Characters]] (carryover): derive and implement the sliding-window invariant; test duplicate and boundary cases.
- [ ] DSA Hard — [[Trapping Rainwater]] (carryover): derive the two-pointer invariant; compare prefix/suffix maxima and test edge cases.
- [ ] LLD — Parking lot (carryover): specify entities/interfaces, allocation, concurrency, extensibility, and tests.
- [ ] Weekly resume drill — Redis Streams (carryover): deliver a concise system walkthrough; check assumptions and substantiate the stated throughput/pod figures.

Encouragement: Treat this as a fresh baseline—one honest, unaided attempt is a solid step forward.

| 2026-11-28 | Longest Substring Without Repeating Characters (carryover) | Deferred — no update | — | Unaided Java attempt; log invariant, errors, confidence, next review |
| 2026-11-28 | Trapping Rainwater (carryover) | Deferred — no update | — | Unaided Java attempt; log invariant, errors, confidence, next review |
| 2026-11-28 | Parking Lot LLD (carryover) | Deferred — no update | — | Reattempt; capture trade-offs and confidence |
| 2026-11-28 | Redis Streams resume drill (carryover) | Deferred — no update | — | Weekly resume item; validate assumptions/metrics |

## Day 5 — 2026-11-29 (carryover; no explicit status update)

The 2026-11-28 tasks have no explicit status reply in #check-ins, so they remain unfinished and are carried forward. Keep today bounded to these tasks; the interested-job interview prep queue is empty. Start unaided in Java; log invariant, complexity, edge cases, time, confidence, mistakes, and blockers.

- [ ] DSA Medium — [[Longest Substring Without Repeating Characters]] (carryover): derive and implement the sliding-window invariant; test duplicate and boundary cases.
- [ ] DSA Hard — [[Trapping Rainwater]] (carryover): derive the two-pointer invariant; compare prefix/suffix maxima and test edge cases.
- [ ] LLD — Parking lot (carryover): specify entities/interfaces, allocation, concurrency, extensibility, and tests.
- [ ] Weekly resume drill — Redis Streams (carryover): deliver a concise system walkthrough; verify assumptions and substantiate throughput/pod figures.

Encouragement: Small, honest attempts count—write down where your reasoning gets stuck and build from there.

| 2026-11-29 | Longest Substring Without Repeating Characters (carryover) | Planned | — | Unaided Java attempt; log invariant, errors, confidence, next review |
| 2026-11-29 | Trapping Rainwater (carryover) | Planned | — | Unaided Java attempt; log invariant, errors, confidence, next review |
| 2026-11-29 | Parking Lot LLD (carryover) | Planned | — | Reattempt; capture trade-offs and confidence |
| 2026-11-29 | Redis Streams resume drill (carryover) | Planned | — | Weekly resume item; validate assumptions/metrics |



## Day — 2026-12-25 (IST; carryover and company queue)

No explicit status update for prior assigned work was found in recent #check-ins; do not infer completion. Keep today bounded and use unaided attempts. Fold the Amazon queue theme into existing workload.

- [ ] DSA Medium — [[Longest Substring Without Repeating Characters]] (carryover): state the window invariant, implement in Java, and test repeated-character boundaries.
- [ ] DSA Medium — [[Course Schedule II]] (Amazon queue): derive the topological-order invariant, implement in Java, and test cycles/disconnected nodes.
- [ ] HLD — Design a rate limiter (Amazon queue): define APIs/requirements, compare token bucket and sliding window, discuss distributed consistency, hot keys, failure behavior, and tests.
- [ ] Weekly resume drill — Redis Streams: give a 2-minute walkthrough; explain consumer-group recovery/retries and validate stated throughput/pod figures without inventing metrics.

For both DSA tasks: explain brute force, approach/invariant, complexity, implementation, edge cases, then record time, confidence, and errors. No mastery is assumed.

Encouragement: Focus on clear invariants and honest evidence; one deliberate attempt at a time.

| 2026-12-25 | Longest Substring Without Repeating Characters (carryover) | Planned | — | Unaided Java attempt; invariant, errors, confidence, next review |
| 2026-12-25 | Course Schedule II (Amazon queue) | Planned | — | Unaided Java attempt; cycle cases, errors, confidence |
| 2026-12-25 | Rate Limiter HLD (Amazon queue) | Planned | — | Requirements, algorithms, distributed trade-offs, failure modes |
| 2026-12-25 | Redis Streams resume drill | Planned | — | Weekly item; validate assumptions and metrics |
