# Hi, I’m Sepehr Mohaghegh ☁️

Sepehr means *sky* in Persian. I go by Sky.

I’m a backend and infrastructure engineer. I’ve built trading systems, blockchain indexers, and observability tools. In fintech, I’ve worked as a backend team lead and VP of Engineering.

I started programming in 2009. These days I’m especially drawn to Go, Linux, and database performance. I still care when two buttons are a pixel out of alignment.

## Things I’ve built

- **[rpcmesh](https://github.com/sky93/rpcmesh)** routes JSON-RPC requests across multiple providers. It respects each provider’s rate limits and retries elsewhere when a node falls behind.
- **[Airlock](https://github.com/sky93/airlock)** uses the macOS packet filter to keep traffic from falling back to a direct connection when a VPN drops. A Swift menu bar app shows what’s getting blocked.
- **[Taskflow](https://github.com/sky93/taskflow)** runs background jobs in Go using a MySQL table as the queue. It handles locking, retries, timeouts, and graceful shutdown.
- **[TraceSight](https://github.com/sky93/trace-sight)** brings distributed tracing to Go applications through a pluggable interface, with a Sentry driver and Fiber integration.

## Upstream contributions

- **GoFiber** — Added [support for reusing an existing Redis client](https://github.com/gofiber/storage/pull/1680), with tests and benchmarks.
- **PostHog** — Fixed Docker Compose settings for [recording](https://github.com/PostHog/posthog/pull/91403) and [playing back](https://github.com/PostHog/posthog/pull/91392) sessions in self-hosted deployments.

---

[Stack Overflow](https://stackoverflow.com/users/2570054/sky) · [Telegram](https://t.me/sky93)
