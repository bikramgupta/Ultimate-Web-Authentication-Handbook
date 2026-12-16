# Chapter 1 setup

Use the requested language. If none, offer Python, Node.js or Go. For a reader studying headers, only curl and a browser with a Network panel are needed. Skip Telnet, standalone OpenSSL, Flutter and unrelated language tools unless a particular exercise needs them. Check curl -V for HTTP features.

## Python

In python-js/chapter-1 inspect imports and the Flask pin in ../requirements.txt. This example needs Flask (observed 3.1.2). Use an existing compatible project environment or offer uv versus built-in venv. Avoid installing the whole book's dependencies.

- uv path: uv venv .venv then uv pip install --python <venv-python> "Flask==3.1.2"
- Built-in path: python3 -m venv .venv then <venv-python> -m pip install "Flask==3.1.2"
- Substitute .venv/bin/python on Unix or .\.venv\Scripts\python.exe on Windows. Verify with <venv-python> -m flask --version.
- Launch with <venv-python> -m flask --app main:app run --no-debugger --no-reload --host 127.0.0.1 --port 8080. Avoid running main.py directly because this revision enables debug on all interfaces.

## Node.js

In nodejs-js/chapter-1/main inspect package.json, package-lock.json and runtime constraints. Use compatible installed Node and npm or the reader's chosen manager. In a fresh directory use npm ci --ignore-scripts then npm ls --depth=0. Expected direct packages are express, cookie-parser and uuid. npm ci replaces node_modules, so verify existing dependencies first and avoid resetting a working directory.
The sample omits a bind address. For local use, copy index.js to a new, untracked practice file beside it, changing only app.listen(8080, to app.listen(8080, '127.0.0.1', after verifying the exact call. Never overwrite an existing file. Run node on the practice copy. Keep the original intact.

## Go

Check go version against go-flutter/chapter-1/main/go.mod and verify the relative common module is present. From the main directory use go run . after checking the binding is local. Flutter is unnecessary for this server.

## Verify and hand back

Confirm port 8080 is free before starting. Never kill another process. Python and Node can coexist. Verify both runtime versions if both were requested, then test servers sequentially. Use curl --noproxy "*" -i http://127.0.0.1:8080/hello and check status 200 and a Hello, World! greeting from the new process. Stop only the process you launched after a smoke test unless asked to keep it running. Use dummy data only.
