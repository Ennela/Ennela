# Hi, I'm Kien 👋

Backend-focused developer from Hanoi, Vietnam. I build Java and Spring Boot systems and care most about what happens when requests race, retry or fail halfway.

My two main projects are **StockFlow**, an online shop backend that keeps stock and payments consistent, and **IELTS SmartPrep**, an IELTS practice platform with AI-assisted grading.

## Projects

### 📦 StockFlow (MechNest)

The backend and storefront of an online shop for gaming peripherals.

**[Live demo](https://mechnest.kien5436.id.vn)** · **[API docs](https://mechnest.kien5436.id.vn/swagger-ui.html)** · payments are simulated

**What it does**
- Customers search products, fill a cart, place orders, pay, cancel and request refunds.
- Admins manage products, adjust stock, process orders and read the audit log.

**Problems it solves**

| Problem | Solution | Tested result |
|---|---|---|
| Many customers buy the last item at once | Reserve stock with one conditional SQL `UPDATE` | 20 simultaneous orders for 1 item: 1 succeeds, 19 are rejected |
| A customer's app sends the same order again | `Idempotency-Key` on orders, payments and refunds | 10 identical requests: 1 order |
| The payment result arrives more than once | An order can only move to "paid" from "waiting for payment" | 20 identical callbacks: paid once, stock deducted once |
| Repeated cancellations return too much stock | The same check on every order status change | 20 simultaneous cancellations: stock returned once |
| Unpaid orders hold stock forever | A scheduled job expires orders after a 15-minute payment window | A late payment never revives an expired order |

**Tests:** 1,940 backend tests (35 for concurrency, 1,039 in the injection and XSS suites) and 83 frontend tests, all passing in CI.

**Tech:** Java 21 · Spring Boot 4 · Spring Security (JWT) · MySQL · Flyway · Testcontainers · React · TypeScript · Docker

### 📚 IELTS SmartPrep

An IELTS practice platform for Listening, Reading, Writing and Speaking.

**[Live demo](https://kien5436.id.vn)** · sign in to practise

**What it does**
- Learners take timed practice and full mock tests, then review their answers and progress.
- AI generates practice questions, explains answers, and grades Writing on the 4 IELTS criteria.
- Learners save vocabulary and review it on a spaced repetition schedule (SM-2).

**Problems it solves**

| Problem | Solution | Result |
|---|---|---|
| Slow AI calls (up to 60 seconds per try) use up the database connections | Keep AI calls outside database transactions | A test checks 12 AI methods; another measures 0 connections held while a full Writing test is graded |
| The AI service fails or slows down | Retry with increasing delays, plus a circuit breaker | Up to 3 tries; calls pause for 60 seconds when at least 60% of the last 10 fail |
| AI costs grow with heavy use | Per-user limits stored in Redis | 10 AI requests per minute and 50 per day by default |
| Learners extend their mock test time from the browser | The server sets and checks every deadline | Answers sent more than 60 seconds after the deadline are not graded |
| Password guessing | Temporary login lock | Sign-in locks after 5 failed attempts within 15 minutes, per account and IP address |

**Tests:** 1,041 backend tests (112 of them integration tests) and 248 frontend tests, all passing in CI.

**Tech:** Java 17 · Spring Boot 3 · Spring Security (JWT) · MySQL · Flyway · Redis · MinIO · Google Gemini · Resilience4j · React · Docker

<sub>Test counts are from CI runs on 23 December 2026.</sub>

## Tech stack

| Area | Tools |
|---|---|
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA / Hibernate, REST |
| Data | MySQL, Redis, Flyway |
| Frontend | React, TypeScript, Vite |
| Testing | JUnit, Mockito, Testcontainers, Vitest |
| DevOps | Docker, GitHub Actions |

## Contact

📫 [remkyorosi@gmail.com](mailto:remkyorosi@gmail.com) · [Facebook](https://www.facebook.com/nguyenkien.sora/)
