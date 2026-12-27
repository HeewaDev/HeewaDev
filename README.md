<img src="assets/kilim.svg" alt="" width="100%">

<br>

### Hiwa

Backend and systems engineer

I design, build and run systems where a wrong answer costs someone money. These are the kinds of problems I work on.

#### The payment timed out. Did it go through?

Retry, and you may charge twice. Refund, and you may give money away. So "unknown" is a state of its own: the order is held, every attempt carries an idempotency key, and reconciliation settles it later against the other side's records. The ledger is double-entry, and Postgres enforces that it balances, so a bug in the application can't quietly break it.

#### Blocking attacks without blocking customers

I'm building a gateway in Rust that inspects every request: about 28,000 a second on four shared cores, with a p99 around 4 ms. The hard part is being right. When I first ran it against a million recorded legitimate requests, it blocked 3.17% of them. Three days later it was 0.475%, measured on the half I hadn't tuned on.

Live traffic then found what the tests hadn't. It flagged another server's webhook, because the scoring assumed every client was a browser, and a client that only ever writes looked like a bot. I reproduced it, fixed the model, and watched eight days of live traffic before closing it. It still only logs its decisions. It has to earn the right to block.

#### Changing a table while people are using it

Indexes are built concurrently. New constraints go in unvalidated and are checked afterwards, so writes don't queue behind a migration.

#### Tools

<samp>TypeScript &nbsp; Node.js &nbsp; NestJS &nbsp; Rust &nbsp; Postgres &nbsp; Redis &nbsp; Docker</samp>

<br>

[LinkedIn](https://www.linkedin.com/in/hiwa-sadraldeen/)

<br>

<img src="assets/kilim.svg" alt="" width="100%">
