# Introduction to Web Authentication

## Remembering a visit

A shop remembers a basket before sign-in. What does the shop know about the shopper? Separate continuity, identity and permission. For a follow-up, ask whether a building pass also opens the lab and who decides.

In `go-flutter/chapter-1/main/main.go`, compare the count in the browser at `/count` with the server-side count at `/session`. Ask what happens at `/resource` after two anonymous visits to `/session`. The counter map records visits. The login map links a session ID to a user. Without that link the resource handler redirects to login.

## Following a request

Ask what the browser sends automatically and what that tells the server about the person’s intent. For the form examples, distinguish showing a form from submitting credentials. Compare the Go example with `python-js/chapter-1/main.py`, which uses POST for credentials. The Node entry point is `nodejs-js/chapter-1/main/index.js`. Go and Node include transfer examples and a sibling `csrfsrv/`. Python lacks those examples in the reviewed revision.

## Reading a curl trace

Separate the connection’s local and remote addresses from its HTTP version. Either IPv4 or IPv6 can carry HTTP/1.1 and HTTP/2 over TCP or HTTP/3 over QUIC over UDP. For HTTPS, TLS normally verifies the server. Ask how a browser can connect securely before the visitor signs in.

Check `curl -V` first. Compare `curl --http1.1 -I https://example.com` with `--http2` when supported. Read the actual response version. Try `--http3-only` only with a compatible build and endpoint. Vary `-4` and `-6` separately to explore address families.
