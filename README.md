<picture>
  <source media="(max-width: 600px)" srcset="assets/header-narrow.svg">
  <img src="assets/header.svg" alt="Denys Skira, Software Engineer. Backend, distributed systems, platform. Birmingham, UK, open to remote, looking for backend / platform engineering roles." width="820">
</picture>

I build backend and platform systems, mostly in Java, Rust and Go, and I'm
currently going deeper into distributed systems. I design for recovery when
a dependency goes down or a job is interrupted, and I measure whether a change
helped before I keep it.

BEng (Hons) Software Engineering, Edinburgh Napier, First Class.

### Selected work

**[snipe-cli](https://github.com/dsk1ra/snipe-cli)** · Go, Ollama, LaTeX\
A job-posting triage pipeline that runs on local AI models. It scores a posting
against a master CV in stages of increasing cost, then builds a one-page CV for
the roles that pass. Content is selected from the master CV, not generated, and
ranked by its relevance to the posting and the keywords it uses.
[Design notes and benchmark](projects/snipe-cli.md)

**[lorg](https://github.com/dsk1ra/lorg)** · Rust, ratatui, SQLite\
A Linux system monitor with a responsive terminal UI that works down to 30×10,
where btop's default layout needs 80×24. It reports CPU, GPU, memory, disk and
network usage with a per-process breakdown, and records 30 days of history so a
load spike can be traced to the program behind it. It also resolves which process
is holding or locking a file, and can terminate it.
[Design notes](projects/lorg.md)

**marshmallow-shop** · TypeScript, Astro, Cloudflare Workers, D1\
A production e-commerce platform with custom basket, checkout and payment logic.
Ordering is request-based, and a payment link is issued only after the owner
approves the order. Online payments are verified with the provider's API and
processed idempotently. An admin dashboard covers orders, catalogue, stock and
sales. Private repository. [Design notes](projects/marshmallow-shop.md)

Earlier: [Re:Link](https://github.com/dsk1ra/re-link), an end-to-end encrypted
remote desktop (Rust, Flutter, WebRTC), and
[de-store](https://github.com/dsk1ra/de-store), an event-driven store
(Java, Kafka, Kubernetes).

### Contact

Looking for backend or platform engineering roles, in Birmingham or remote.

[denys.skira@gmail.com](mailto:denys.skira@gmail.com) · [LinkedIn](https://www.linkedin.com/in/denys-skira/)
