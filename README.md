# Hi, I'm Kien 👋

Backend-focused developer from Hanoi, Vietnam. I build Java and Spring Boot systems and care most about what happens when requests race, retry or fail halfway.

My two main projects are **StockFlow**, an online shop backend that keeps stock and payments consistent, and **IELTS SmartPrep**, an IELTS practice platform with AI-assisted grading.

## Projects

### 📦 StockFlow (MechNest)

The backend and storefront of a gaming peripherals shop, built to prove that orders, stock and payments stay correct under concurrent requests and duplicate callbacks.

**[Live demo](https://mechnest.kien5436.id.vn)** · **[API docs](https://mechnest.kien5436.id.vn/swagger-ui.html)** · payments are simulated

- **No overselling:** stock is reserved with a single conditional `UPDATE`. In the integration test, 20 concurrent orders for the last unit give exactly 1 success.
- **Safe retries:** `Idempotency-Key` on orders, payments and refunds, so a repeated request does not create a second order.
- **Guarded order states:** payment, cancellation and expiry compete for the same row, and only one can win.
- **Traceable stock:** every change is written to a stock ledger, and admin actions go to an audit log.

**Tech:** Java 21 · Spring Boot 4 · Spring Security (JWT) · MySQL · Flyway · Testcontainers · React · TypeScript · Docker

### 📚 IELTS SmartPrep

A practice platform for Listening, Reading, Writing and Speaking, with timed mock tests, AI grading for Writing and Speaking, and progress tracking.

- **AI that can fail safely:** Gemini calls sit behind retry and a circuit breaker, and never hold a database transaction open.
- **Fair exam timing:** deadlines are set by the server, so changing the clock in the browser has no effect.
- **Generated listening audio:** a Python text-to-speech service produces the recordings, stored in MinIO.
- **Vocabulary review:** spaced repetition based on the SM-2 algorithm.

**Tech:** Java 17 · Spring Boot 3 · Spring Security (JWT) · MySQL · Flyway · Redis · MinIO · Google Gemini · Resilience4j · React · Docker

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
