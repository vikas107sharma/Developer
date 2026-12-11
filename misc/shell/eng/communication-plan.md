# Interview Communication Plan

**Goal:** formulate and deliver clear answers on the spot in backend technical interviews.

*Line references (L323) point to `transcript` in this folder.*

---

## 1. Key findings

### What the evidence covers

- **Work meetings** (L1–537): about 3,400 words from you.
- **Three interviews you conducted** (L541–772): about 3,400 words from you, mostly questions you asked.
- **Not covered:** you answering interview questions. Everything about how you answer stays untested until you record candidate-style mock interviews.
- **How the counts were made:**
  - They leave out short listening replies ("Hmm", "Okay").
  - They leave out lines that appear to be other speakers (L26–27, L44, L163–165, L494–501, L554–558, L709).
  - They are **approximate**. The transcription splits lines at pauses, mishears some words ("super tells" for Supertails), and may not capture every filler.

### What was measured

| Approximate counts | Meetings | Interviews you conducted |
|---|---|---|
| "uh" / "um" | 85 (about 2.5 per 100 words) | 3 (about 0.1 per 100 words) |
| Restarts inside a sentence (not counting one-word repeats like "we— we") | about 25 | about 11 |
| Sentences left unfinished (some may be interruptions) | about 15–20 | about 4 |
| Hindi-pattern phrases (section 1, problem 4) | about 19 | about 26 |

You hesitated far less while asking interview questions. That does **not** show how you answer them, because:

- you may have prepared the questions,
- you controlled the topic,
- the sessions may have been transcribed differently.

A recorded candidate mock will show which pattern your answers follow.

### Problems the evidence supports

#### 1. The main point comes late

**What it looks like:** you start with background, or with whatever comes to mind first. The conclusion arrives at the end, or never.

**Why it matters in interviews:** interviewers judge clarity from the first few sentences. If the point is late, they interrupt or lose the thread.

**Evidence (meetings):**
- L233–237, the webhook discussion:
  - The point comes last: "So I don't think, uh, this will be the case. / So once I get the logs from their side, then I can check."
  - Before it: "Uh, so, uh, I'm telling to, uh, to, means they are, they, let's say they are sending the webhooks and maybe the case that our backend is not able to process it…"
- L323 starts as a yes/no question about server load, changes direction twice, and only then reaches the real idea: the request may take time to *reach* the server.

**Status:** shown in meetings. Untested in interview answers.

#### 2. You stop mid-sentence to search for a word, then restart or abandon the sentence

**What it looks like:**
- The next word isn't ready.
- You stall ("uh", "the…", a mid-phrase "let's say" or "like").
- Then you restart with a different structure, or drop the sentence.
- Sometimes you stack several words and end with "or whatever".

**Why it matters:**
- Each restart makes the listener discard what they just heard.
- "Or whatever" and "kind of thing" sound unsure.

**Evidence:**
- **Six unfinished starts in ten lines** (L324–333, meetings): "Uh—" / "Maybe there could be—" / "We have changed—" / "Okay, let me— let me check what could be the reason." / "It is, uh—" / "What about the—"
- **Stalls right before the key word:**
  - "payment could be splitted between, uh, multiple among. / Stores." (L253–254, meetings)
  - "Someone updates his, let's say, his wallet account, wallet amount, or something." (L753, interview)
  - "First one is the, like, we can store objects." (L601, interview)
- **Restarts that change structure:**
  - "Basically, the—sorry, basically, he can—basically, you have to allow email and phone number both." (L739)
  - "now I have to send, now I have to tell frontend that he can, he have to read from master?" (L756)
- **Sentences that fall apart:** "We don't want that there will be one type delivery type that will be now. / To more fields." (L440–441, meetings)
- **Vague endings:**
  - "the real appointment kind of thing" (L133)
  - "a doc or whatever, a MD file" (L445)
  - "generate or develop or whatever you can say" (L604)

**Status:** strongly shown in meetings, present but rarer in interviews. This is the most frequent problem in the transcript. Untested in answers.

#### 3. Repeating instead of adding something new

**What it looks like:**
- The same idea appears twice in one sentence.
- Or, when the listener doesn't follow, you say the whole thing again in the same form, often longer.

**Why it matters:** when an interviewer looks confused, saying the same thing again rarely helps. A different angle does.

**Evidence:**
- **Within a sentence:**
  - "the server is not getting requests even, it is taking time to get requests" (L323)
  - "the orders that has been delivered and PDF has not been generated for and filters out the orders for which PDF has not been generated" (L614)
- **Whole restatements** (interviews you conducted): at least 7 questions were restated in similar words after the candidate didn't follow. For example, the JWT force-logout requirement:
  - L580: "…he can log out any users from the backend."
  - L582: "…so that he can log out any users from the backend."
  - L583: "So let's say I am the admin. I so they have the authority to log out any particular users."

**Status:** within-sentence repetition is shown in both settings. Whether you restate this way when your *answer* isn't understood is untested.

#### 4. Hindi phrase patterns in English (about 45, counted by hand)

These appear in both meetings and interviews, which suggests they are automatic habits. That makes them likely to appear in your answers. They are a short, fixed list, so they are quick to fix.

| Pattern | About how many | Your line | Natural English |
|---|---|---|---|
| Question in statement order | 13 | "Why we cannot use SQL?" (L599) · "So how it will happen?" (L603) · "what we can do?" (L568) · "What are the measures will you take here?" (L733) | "Why can't we use SQL?" · "How would that work?" · "what can we do?" · "What measures would you take?" |
| "explain me / explain you" | 9 | "So let me explain you." (L748) | "Let me explain." · "Can you explain…?" |
| "only" for emphasis (Hindi *hi*) | 10 | "on production only" (L314) · "check this tomorrow only" (L438) · "at that time only he refreshes" (L753) | "directly on production" · "check this tomorrow" · "right at that moment" |
| "Means…" to start a sentence (Hindi *matlab*) | 5 | "Means either it will be written in both the DBs, or…" (L631) | "In other words, …" / "That means…" |
| "…, no?" tag (Hindi *na*) | 5 | "consultation is for half an hour, no?" (L191) | "…, right?" |
| Others | 3 | "I'm saying what?" (L101) · "Because what?" (L412) · "What all access…" (L455) | "What I mean is…" · "Here's why: …" · "What access…" |

#### 5. Grammar slips (lower priority)

- **he/it + "have" or "give":**
  - "Deepak have the context" (L343)
  - "this product have no EDD" (L406)
  - "Once Joyce give me" (L451)
  - "he have to read" (L756)
- **Verb forms:**
  - "splitted" (L253) → "split"
  - "we already have did" (L235) → "have done"
  - "the RCA which I have gave you" (L447) → "gave you"
  - "keeping you wait" (L590) → "waiting"

These rarely block understanding. Fix them through recordings after the first three problems improve.

### Still unknown: test these in mock interviews

- How quickly you start answering a technical question.
- Whether your first sentence answers the question.
- How you structure a concept or design explanation under time pressure.
- How accurate your technical content is when spoken, not written.
- How you handle a question you can only partly answer.
- Whether your hesitation in answers looks like your meetings or like the interviews you conducted.

### Possible causes (hypotheses, not facts)

- **You build the English sentence word by word while speaking.** When the next word isn't ready, the sentence stops or restarts.
  - Fits: stalls just before key nouns, and restarts.
  - Test: answer the same question in Hindi, then in English. If the Hindi version flows and the English one doesn't, practise English speaking. If both struggle, practise structuring answers.
- **You start speaking before choosing the first sentence,** so background comes out first.
  - Fits: conclusions at the end (L236–237).
  - Test: in mocks, check whether pausing 3–5 seconds to choose a first sentence fixes it.
- **Hesitation depends on preparation or familiarity.**
  - Fits: the meetings-vs-interviews contrast, but other explanations are possible (listed above).
  - Test: compare prepared topics with unfamiliar ones in mocks.

The transcript cannot tell you anything about your general thinking or processing speed.

### Patterns that already work (reuse them)

- **Summarizing the other person:** "So you are saying that…" (L59, L189, L219, L267)
- **Reasoning with conditions (L294):** "if you are sure that you have these 10 fields… then you can use SQL. Else, you can use Mongo because Mongo is better in handling the unstructured data."
- **Sequencing (L360):** "Then we analyze them, then we decide one. Then we tell Claude…"
- **A claim with its reason (L215):** "it doesn't matter, because there will be one API… Because UI is just for user convenience."

**Top three to work on:**
1. Point-first answers.
2. Continuing past a missing word instead of restarting.
3. Saying things once, then changing the angle if needed.

Fix the Hindi phrases alongside these. They take little effort.

---

## 2. How to speak in an interview

### Start with the point

Choose your first sentence before you speak. A short silent pause is fine. Then add the reason, an example, or the steps.

| Situation | First sentence |
|---|---|
| Direct answer | "The short answer is…" / "I'd use X, because…" |
| Concept | "X is… It exists to…" |
| Choice between options | "I'd pick X over Y here, mainly because…" |
| It depends | "It depends on… If…, I'd…; otherwise…" *(you already reason this way, L294)* |
| Problem or debugging | "The most likely cause is…" / "I'd start by checking…" |
| Design | "At a high level, I'd split this into…" |
| Partly known | "I haven't used X in production, but here's how I understand it: …" |

### One idea per sentence

- Finish a sentence when the idea is complete, not when you run out of breath.
- If you hear yourself chaining "and… and… and", stop and start a new sentence.
- Connect sentences with natural words: *because*, *so*, *but*, *for example*, *then*. There's no need for "therefore" or "as a result" in speech.

### When a word doesn't come

Keep moving forward. Don't go back and restart the sentence. In order:

1. **Use a simpler word:** "split across stores", not a search for "between… among…".
2. **Describe it:** "the copy of the database we read from" instead of searching for "replica".
3. **Pause silently** for a second or two. Silence sounds like thinking; "uh, let's say, like" sounds like being lost.
4. **Pick one word and continue.** Not "generate or develop or whatever".

### Say it once, then change the angle

If the interviewer didn't follow, don't repeat the same sentence. Try one of these, and make it shorter than the first attempt:

- **An example:** "For example, a user updates their phone number and refreshes immediately."
- **A number:** "The replica is about 5 seconds behind."
- **The key constraint:** "The issue is that a JWT is checked without a database lookup."

### Taking time to think

- Say it once, openly: "Let me think for a few seconds." or "Let me structure this." Then stay silent while you choose your first sentence.
- For design questions, it's normal to say: "Can I take a minute to note down the components?"

### Clarifying questions

Put the helper verb before the subject: *can we*, *should I*, *will it*, *does it*.

- "Should I design for reads or writes first?"
- "Can the data be a few seconds stale?"
- "How many requests per second should I plan for?"
- "Is it okay if I assume a single region?"

### Answer shapes

- **Concept** ("Explain the event loop"):
  1. What it is, in one sentence.
  2. Why it exists.
  3. How it works, in 2–3 steps.
  4. A short example.
  5. One limitation.
- **Design** ("Design an invoice pipeline"):
  1. Restate the problem in one sentence and ask 1–2 clarifying questions.
  2. Give the high-level approach in one sentence.
  3. Walk through the components, one or two sentences each.
  4. Name the bottleneck and how you'd scale it.
  5. Name one trade-off.
- **Debugging** ("Latency jumped after a deploy"):
  1. Your first check.
  2. What each result would tell you.
  3. The most likely cause.
  4. The fix and how you'd prevent it next time.
- **Trade-off** ("SQL or NoSQL for this?"):
  1. Your choice.
  2. The deciding reason.
  3. When you'd choose the other option.
- **Your project or experience** ("Tell me about a system you built"):
  1. The problem it solved.
  2. Your role.
  3. One key design decision and why you made it.
  4. The result.
  5. What you'd change.

### Phrase swaps

| Instead of | Say |
|---|---|
| "explain me" / "explain you" | "explain" / "explain to me" |
| "how it will work?" | "how will it work?" |
| "…, no?" | "…, right?" |
| "Means…" | "In other words, …" / "That means…" |
| "tomorrow only" / "at that time only" | "tomorrow" / "right at that moment" |
| "I'm saying what?" | "What I mean is…" |
| "Because what?" | "Here's why: …" |
| "or whatever" / "kind of thing" | Pick one word and stop |

---

## 3. Your sentences, improved

**Asking about a possible cause (L323)**
- **You:** "Okay, that is correct, but, uh, is there— is this because of server load or— I mean, it's taking 4 seconds, but there could be other reasons also, like the server is not getting requests even, it is taking time to get requests, and then it may process it finish very fast."
- **Better:** "Is the 4-second delay caused by server load? There could be another reason. The request might take time to reach the server, and then the server processes it quickly."
- **What changed:** one question first, then the alternative as its own sentence. "Reach the server" replaces three attempts at the same idea.

**Giving a conclusion (L235–237)**
- **You:** "Uh, so, uh, I'm telling to, uh, to, means they are, they, let's say they are sending the webhooks and maybe the case that our backend is not able to process it. So in that case, we have to do some modifications. But we already have did these things. / So I don't think, uh, this will be the case."
- **Better:** "I don't think the problem is on our side. One possibility was that they send webhooks and our backend fails to process them, but we've already handled that. Once I get their logs, I can confirm."
- **What changed:** the conclusion moved from last to first.

**Explaining a component (L273)**
- **You:** "The master payment is the one which handles the cashier rejection verification and all that blocking part. Who one, who is blocked, who is able to edit. So that is not there."
- **Better:** "The master payment controls cashier verification and rejection. It decides which payments are blocked and which can be edited. On the delivery side, we don't have one."
- **What changed:** "and all that" is gone. The fragment became a sentence with a verb ("It decides…"). "That is not there" now says what is missing.

**Summarizing a scenario (L252–254)**
- **You:** "So basically the overview is. / That, uh, payment could be splitted between, uh, multiple among. / Stores. And it can be from different brands as well."
- **Better:** "Here's the overview. One payment can be split across multiple stores, and those stores can belong to different brands."
- **What changed:** "across" avoids the between/among choice that caused the stall. "Here's the overview." is a complete sentence.

**Explaining what you need (L440–441)**
- **You:** "We don't want that there will be one type delivery type that will be now. / To more fields. So I want to know how these fields are being used on the app so that I can find or figure it out what could be— what could happening and what may have broken."
- **Better (meaning guessed from L537):** "We now send two more fields along with the delivery type. I want to know how the app uses them, so I can figure out what broke."
- **What changed:** the second sentence has one purpose, stated once. The first sentence had to be guessed, which is exactly what your listener had to do.

**Describing a system (L614)**
- **You:** "And so simply there is a cron which is running in every one hour and it fetches the database and the queries for the orders that has been delivered and PDF has not been generated for and filters out the orders for which PDF has not been generated and then take those orders. After that, the cron generates the PDF."
- **Better:** "A cron job runs every hour. It fetches delivered orders that don't have an invoice yet. For each order, it generates the PDF and uploads it to S3."
- **What changed:** one action per sentence, and each detail said once. This is how to walk through components in a design answer.

**Explaining a concept (L749–750)**
- **You:** "…there is 5 seconds of replication length. So whenever something writes in the master DB, it takes 5 seconds to replicate to its replica, replication DB. So suppose one customer writes or updates his details, let's say his phone number, and now he, on that instant, only refreshes the page. At that time, he will see the stale data."
- **Better:** "Our replicas lag about 5 seconds behind the primary. So if a user updates their phone number and refreshes straight away, the read goes to a replica and they see the old number."
- **What changed:** the fact, then its consequence. "Replication lag" is the standard term. "On that instant, only" became "straight away".

**Clarifying (L101, L112)**
- **You:** "Uh, yes, I know, but the frontend team— I'm saying what?" · "How do you know means? Uh, we— we have to implement a test flow, no?"
- **Better:** "Yes, I know. What I mean is, has anyone from the frontend team had the KT?" · "Sorry, what do you mean by that? We need a separate test flow, right?"

**Asking an either/or question (L406, L412)**
- **You:** "But, uh, this product have no EDD or is it slow that's why?" · "Should I call Jayas again? Because what? I can see in the logs that there is no lag."
- **Better:** "Is the EDD missing for this product, or is it just slow?" · "Should I call Jayas again? The logs don't show any delay."

---

## 4. Daily routine (about 28 minutes)

Record everything on your phone. Use the question bank in section 5. Don't read up on a question before answering it.

| Block | Time | What to do |
|---|---|---|
| **1. Cold answers** | 12 min | Pick 2 questions at random. Start speaking within about 5 seconds, using a first-sentence frame from section 2. Answer each for 2–3 minutes, recording. Don't stop to restart. If a word doesn't come, keep going. |
| **2. Review and redo** | 8 min | Listen to one of the two answers. Note: seconds before your first real sentence, whether that sentence was the point, unfinished or restarted sentences, repeated points, phrase-swap slips, and any technical mistakes. Then answer the same question again straight away, without notes. Make it shorter and point-first. Look up technical gaps later, outside this routine. |
| **3. Recall and explain** | 8 min | Without notes, explain something from the last day or two: a bug you fixed, a design decision, or a concept you read about. Use problem → cause → what you did → result, for 2–3 minutes, recorded. If time allows, do it once more, shorter. |

**Once a week:** replace the routine with a 30–40 minute mock interview. Use a person, or an AI voice mode set to ask follow-up questions. Answer 4–5 questions, including one project question. Record it; this is your weekly measurement (section 6).

**Optional, for general communication:** after an anime episode or a news segment, retell it aloud in 2–3 minutes: setup → problem → turning point → outcome → your opinion.

---

## 5. Question bank (SDE-2 backend)

### Your work (asked in almost every SDE-2 round)
1. Walk me through a system you own, end to end.
2. Tell me about a production incident you handled. What was the root cause?
3. Describe a design decision you made and its trade-off.
4. What would you change in your current system's architecture, and why?
5. Tell me about a time you disagreed with a technical decision.

### Node.js and JavaScript
6. How does the event loop work? What is libuv's role?
7. Order of execution: `console.log`, `process.nextTick`, a resolved promise, `setTimeout(0)`, `setImmediate`.
8. What happens to a Node server during a CPU-heavy task? How do you offload it?
9. `Promise.all` vs `allSettled` vs `race` vs `any`.
10. Streams and backpressure: when and why?
11. How would you find a memory leak in a Node service?

### Databases
12. How do indexes work? How do you order columns in a composite index?
13. Why might a query not use an index?
14. Isolation levels: which anomalies does each prevent?
15. SQL or NoSQL for storing payment webhooks with varying payloads?
16. Update 10 million rows in a live, heavily used table without hurting production.
17. Offset vs cursor pagination.
18. Read-after-write consistency with replica lag.
19. How do you choose a shard key?

### Caching
20. Cache-aside vs write-through vs write-back.
21. How do you invalidate a product cache when the price changes?
22. A hot key expires while 1,000 requests are reading it. What happens, and how do you prevent it?
23. Distributed locks with Redis: how, and what are the risks?

### Distributed systems and messaging
24. How do you make a payment API or webhook handler idempotent?
25. At-least-once vs exactly-once delivery.
26. Saga vs two-phase commit. What is the outbox pattern?
27. Kafka partitions and ordering guarantees. What does consumer lag mean?
28. Retries, exponential backoff and dead-letter queues.

### APIs and security
29. Rate limiting: token bucket vs sliding window.
30. JWT vs server sessions. How do you force-logout a user with JWT?
31. Why is bcrypt deliberately slow?
32. Design OTP login and prevent brute force.

### System design
33. URL shortener.
34. Rate limiter as a shared service.
35. Notification service (email, SMS, push).
36. E-commerce checkout with inventory reservation.
37. Invoice PDF generation for thousands of orders per hour.
38. Report export ("Download PDF" for 3 months of data).
39. Chat or live updates with WebSockets, including deployments with 10,000 open connections.

### Production and debugging
40. p99 latency jumped from 200 ms to 2 s after a deploy. How do you investigate?
41. It works locally but fails in production. What are your steps?
42. Database CPU is at 100%. What do you check first?
43. Traffic will go from 100 to 5,000 requests per second during a sale. How do you prepare?

### Your domain (payments, data pipelines, Kafka)
44. How did you make payment processing idempotent? What happens if the same request arrives twice?
45. Why shouldn't money be stored as a float? How do you store and calculate amounts?
46. How do you reconcile your payment records with a gateway or bank statement?
47. Walk me through ingesting a 2 GB CSV file: parsing, validation, bad rows, and re-uploads of the same file.
48. How do you process Shopify webhooks reliably: verification, retries, duplicates, and ordering?
49. What happens during a Kafka consumer-group rebalance? How do you avoid processing a message twice?
50. How do you keep per-key ordering in Kafka while still scaling consumers?
51. PostgreSQL: how does `SELECT … FOR UPDATE` work, and when would you use it?
52. Python: what is the GIL? When would you use asyncio, threads, or processes?

---

## 6. Tracking progress

### What to measure

Use the weekly mock-interview recording. Score each answer:

1. **Time to start:** seconds from the end of the question to your first real sentence ("uh", "so" and "okay" don't count).
2. **Point first:** did your first sentence state the main point? (yes / no)
3. **Stalls and unfinished sentences:** times you got stuck mid-sentence, restarted, or left a sentence unfinished. Don't count every "uh". Count only the stalls that broke the flow.
4. **Repetition:** how many times you restated a point without adding anything new.
5. **Clarity and accuracy:**
   - Clarity, 1–5: could someone who doesn't know the topic follow you?
   - Accuracy, 1–5, plus a list of any technical mistakes.

   Ask your mock partner to score these. Otherwise, check against a reference answer you look up afterwards.

**Baseline:** your first mock interview. The transcript has no candidate answers to compare against.

**Rough targets by week 8:**
- Start within about 5 seconds.
- First sentence states the point in at least 4 of 5 answers.
- No more than one unfinished or restarted sentence per answer.
- No repeated points.

### Weekly log

| Week | Avg time to start (s) | Point first (x/5) | Stalls + unfinished per answer | Repeats | Clarity (1–5) | Accuracy (1–5) | Fix for next week |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |
| 6 | | | | | | | |
| 7 | | | | | | | |
| 8 | | | | | | | |

**After each week:** pick **one** thing to fix next week, the one that cost the most clarity. Not five.

**Once a month:** listen to 5 minutes of a real work meeting. Check whether the same habits are improving outside practice too.
