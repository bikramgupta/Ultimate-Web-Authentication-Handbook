# Chapter 1 · Introduction to Web Authentication

Choose prompts that fit the reader. The text after each question is for assessing the answer.

- **Continuity.** A café’s site remembers your usual order before you sign in. What has it established about you? A browser can return saved state without proving the visitor’s identity.
- **Access.** Your library card checks out books. Why might the archive still turn you away? Verifying the cardholder and granting access to a particular collection are separate decisions.
- **HTTPS.** A secure connection is established before you type your password. Whose identity has normally been checked so far? The browser verifies the server for the requested hostname. User sign-in can follow.
- **HTTP.** A trace shows HTTP/2. Can you tell whether the connection used IPv6? Either IP family is possible. Look at the connected address. For a harder variant, ask what changes with HTTP/3. QUIC runs over UDP and still supports either IP family.
- **Intent.** A browser sent a valid session cookie with a form. What evidence is still missing about the user’s action? Automatic cookie delivery alone cannot establish deliberate approval.

## Code challenge

After two visits each to `/count` and `/session`, restart the server with the same configuration and keep the browser cookies. What will each route display on the next visit?

Expect 3 for the cookie counter and 1 for the in-memory session counter. Ask the reader to locate the state that disappeared. Check the chosen source relative to the repository root.

- Python — `python-js/chapter-1/main.py`, inspect `session_visits`.
- Node.js — `nodejs-js/chapter-1/main/index.js`, inspect `cmap`.
- Go — `go-flutter/chapter-1/main/main.go`, inspect `cmap`.
