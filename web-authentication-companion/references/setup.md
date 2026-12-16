# Setting up the companion code

Work on the reader’s computer when authorized local tools are available. Otherwise provide short OS-specific steps and ask for results. A remote sandbox cannot verify a laptop. Never request credentials or full system logs.

1. Identify the exercise and preferred language. Consult the matching setup-N.md if available. For a repository-only request, skip runtime setup. If chapter instructions are missing, inspect the actual manifests and explain any uncertainty.
2. Check the OS, working directory and only the tools required for this task. Use command -v or PowerShell Get-Command, then versions. On Windows use curl.exe and check py -3. Check python3, uv, node, npm and nvm as relevant. nvm may be a shell function. Do not infer absence from one noninteractive shell. Report missing versus optional tools. For a standard-library-only Python example, prefer a compatible existing interpreter. For “check only”, stop here.
3. Reuse a verified checkout. Otherwise clone into a fresh reader-owned directory with Git, using the public URL below. Check symlink support on Windows first. Use a per-clone setting if supported. Do not change global settings, overwrite work or install trust roots. Inspect the selected chapter files and manifests before running anything. Follow the actual revision if paths or dependencies differ.

   git clone https://github.com/sambitdash/Ultimate-Web-Authentication-Handbook.git

4. Ask once about unresolved manager preferences before installing. Offer an existing compatible runtime first. Confirm before installing or switching via nvm, installing uv, changing shell profiles or adding system tools. Use official installers if needed and authorized. Keep existing project environments intact.
5. Follow the selected chapter’s run and verification steps. Report what changed, what actually ran, the working directory and how to restart or stop the example. If blocked, name the unverified step.
