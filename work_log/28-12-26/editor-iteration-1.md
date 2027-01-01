# Editor Review — Iteration 1 (28-12-26)

Scope: `_posts/2022-11-11-how-does-the-internet-work.md`, `_posts/2024-01-15-cli-task-manager.md`, plus `about.markdown` (spotted while reviewing).

Source files are **unchanged**. Approve fixes by number and they will be applied.

---

## Post 1 — "How Does The Internet Work"

### Review report

**1. [Technical Accuracy]** — High
> the browser calls an API (Application Interface Protocol)

API stands for *Application Programming Interface*. Also, a browser loading google.com isn't really "calling an API": it sends an **HTTP request** to a web server.
Suggested fix: _"the browser sends an HTTP request to Google's web server and waits for a response."_

**2. [Technical Accuracy]** — High
> Client sends a Sync request to the Server, Server sends an Async and Acknowledgement back

The handshake is **SYN** (synchronize), **SYN-ACK** (synchronize-acknowledge), **ACK**. "Async" is not part of TCP.
Suggested fix: _"the client sends a SYN (synchronize), the server replies with a SYN-ACK, and the client finishes with an ACK."_

**3. [Technical Accuracy]** — High
> The server sends the "premaster secret" which is encrypted with the public key

It's the **client** that sends the premaster secret, encrypted with the *server's* public key (TLS 1.2 RSA key exchange). In TLS 1.3, used by most sites today, both sides derive the secret with an (EC)DHE key exchange instead, and no premaster secret is sent.
Suggested fix: _"The client generates a 'premaster secret', encrypts it with the server's public key (from the certificate) and sends it. Only the server, which holds the matching private key, can decrypt it."_ Then add one sentence noting TLS 1.3 uses a Diffie-Hellman exchange.

**4. [Technical Accuracy]** — High
> The reason why both of them exist is because once asymmetric encryption has been achieved, it is very hard for a human with their system to decrypt it. We need a lot of servers to decrypt the secret key.

This misstates why both are used. Asymmetric encryption solves *key exchange* (two strangers agreeing on a secret over a public network); symmetric encryption is far faster for *bulk data*. TLS uses the first to set up the second.
Suggested fix: _"Asymmetric encryption is slow but lets two parties who have never met agree on a shared secret safely. Symmetric encryption is fast but needs both sides to already share a key. TLS uses the slow method once, to agree on a key, then switches to the fast one for the rest of the conversation."_

**5. [Technical Accuracy]** — High
> Once these said rules are established, then a decision is made as to the information that is going to be sent back to the user will it be in HTTP format or in HTTPS format.

HTTP vs HTTPS is decided *before* connecting, by the URL scheme (`https://`) and port (443 vs 80), not after the TCP handshake. Also "HTTPS is a more secured address": HTTPS is a protocol, not an address.
Suggested fix: _"Whether the connection is encrypted depends on the URL: `https://` means the browser connects on port 443 and sets up TLS before sending anything; plain `http://` sends everything as readable text."_

**6. [Technical Accuracy]** — Medium
> Here the concept of serialization comes to play.

The term is **sequencing** (TCP *sequence numbers*). "Serialization" means converting data structures to bytes. Also, sequence numbers count *bytes*, not packets, and the initial number is random, not 1.
Suggested fix: replace "serialization" with "sequence numbers" throughout; add _"(strictly, TCP numbers bytes rather than packets, but thinking in packets is a fine mental model)"_.

**7. [Technical Accuracy]** — Medium
> This is because a machine cannot understand plain text, it only understands bytes of data.

Plain text *is* bytes. Data is split into packets so it can be routed independently, shared fairly across the network and retransmitted in pieces when lost.
Suggested fix: _"Large responses are broken into small packets so each can travel the network independently and be resent on its own if it gets lost."_

**8. [Technical Accuracy]** — Medium
> The IP Address is retrieved through a DNS Resolution.

Correct, but DNS is never expanded or explained, and it's the first real step of the journey.
Suggested fix: _"The browser asks DNS (the Domain Name System, the internet's phone book) to translate 'google.com' into an IP address."_

**9. [Technical Accuracy]** — Low
> This connection ... is called the TCP/IP connection.

It's a **TCP connection**; TCP/IP names the protocol suite. Also "It is an updated version of SSL Handshake": fine, but say "TLS replaced SSL, which is now deprecated."

**10. [Grammar & Spelling]** — Medium
> We all know that Internet is a network of networks. ... I can sit in my desk and request for some information ... How is it possible that a machine can retrieve information about something so random.

Suggested fix: _"We all know the internet is a network of networks. I can sit at my desk, ask for some information, and get it within seconds. How can a machine find information about something so random?"_

**11. [Grammar & Spelling]** — Low
- "the concept of IP Addresses come into play" → "comes into play"; lowercase "IP address" throughout
- "to and fro" → "back and forth"
- "How does the client understand how many packets it needs to retrieve." → end with "?"
- "When you look up for anything" → "When you look anything up"
- "sessions keys which will be the same for the both" → "session keys, which are identical on both sides"
- "the both send messages" → "both send messages"
- "Once these said rules" → "Once these rules"

**12. [Tone & Consistency]** — Medium
Several sentences run past 50 words (for example the TLS paragraph, ~180 words in one block). Split the TLS paragraph into a numbered list of handshake steps.

**13. [Content Structure]** — High
The post is a single wall of text with no subheadings and no conclusion.
Suggested fix: add `##` sections: _1. Finding the server (DNS)_, _2. Opening a connection (TCP)_, _3. Moving data (packets)_, _4. Securing it (TLS)_, _Wrapping up_. End with a 2–3 sentence recap of the journey.

**14. [SEO & Discoverability]** — Medium
Title "How Does The Internet Work" is vague and over-promises (the post covers one request).
Suggested fix: _"What Happens When You Type google.com: DNS, TCP and TLS Explained"_. Add `description:` front matter.

**15. [Accessibility]** — Medium
> `![Internet Flowchart]` / `![Handshake Flowchart]`

Alt text should describe what the image shows.
Suggested fix: _"Diagram: browser asks DNS for google.com's IP, then connects to Google's server"_ and _"Diagram of the TCP three-way handshake: SYN, SYN-ACK, ACK"_ (adjust to the actual image).

**16. [Jekyll]** — Low
Images live under `docs/assets/images/`, a leftover path. Consider moving to `assets/images/` (needs both posts' paths updated).

### Summary
- **Total issues:** 16 (plus 7 small grammar items grouped in #11)
- **Severity:** High 6 · Medium 7 · Low 3
- **Quality rating:** 2/5. The idea and the friendly voice are good, but several technical errors would undermine credibility with engineers reading a portfolio.
- **Top 3 fixes:** #3 (premaster secret direction), #2 (SYN/ACK naming), #13 (add structure). Honestly, this post may be worth a **rewrite** rather than a patch.

---

## Post 2 — "CLI Task Manager using Go"

### Review report

**1. [Grammar & Spelling]** — Medium
> My hands on experience are with JavaScript, Python and C++

Suggested fix: _"Most of my hands-on experience is with JavaScript, Python and C++"_

**2. [Grammar & Spelling]** — Low
> The package that is used is [urfave/cli]... This package again provided with documentation

Suggested fix: _"I chose [urfave/cli](...). Its documentation was also easy to read and understand."_

**3. [Accessibility]** — Medium
> can be found [here](https://pkg.go.dev/)

Avoid "here" as link text.
Suggested fix: _"Go's packages are searchable on [pkg.go.dev](https://pkg.go.dev/)."_

**4. [Technical Accuracy]** — Low
> I used sqlite3 since it is extremely easy to use. ... I searched for "database", it returned packages for SQLite3, Postgres, MySQL etc.

Name the actual driver used (e.g. `mattn/go-sqlite3`) and format package names as inline code. Note that `database/sql` is in the standard library.

**5. [Grammar & Spelling]** — Low
> Et voila!

→ _"Et voilà!"_

**6. [Content Structure]** — Medium
No code at all in a programming post, and no reflection on what was learned. Suggest:
- A short code block showing the `urfave/cli` command definition
- A terminal snippet of the app in use
- A "What I learned" section (e.g. Go error handling, `go mod`, how it compared to Python)

**7. [Tone & Consistency]** — Low
> now I think I can program in Go!

Fun, but in a portfolio it can read as overclaiming after 3 hours. Consider _"…and I'm hooked on Go."_

**8. [Jekyll / SEO]** — Low
Add `description:` front matter. The tag `go` is fine; keep it consistent if future posts use `golang`.

### Summary
- **Total issues:** 8
- **Severity:** High 0 · Medium 4 · Low 4
- **Quality rating:** 3.5/5. Clear and readable; it needs code and takeaways to show skill.
- **Top 3 fixes:** #6 (add code and learnings), #1 (grammar), #3 (link text).

---

## About page (`about.markdown`)

- "continous learing" → "continuous learning" (High: visible typos on the most-read page)
- "journey-where" → "journey — where"
- Consider replacing the raw email with a `mailto:` link.
