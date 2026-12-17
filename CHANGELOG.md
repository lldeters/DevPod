# Changelog

## 0.2.10 (2026-12-17)

Security updates of the development tooling. The extension itself is unchanged: neither package is
part of the bundle.

- `vite` 8.3.7 (#30), used by Vitest for the tests:
  [GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7) (critical), code
  execution through a Vite dev server that is reachable over the network. The project starts no
  dev server.
- `semver` 7.8.6 (#30), used by `@vscode/vsce`, `ovsx` and ESLint:
  [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6) (moderate), a ReDoS
  when parsing ranges.

## 0.2.9 (2026-12-10)

Security updates of the development tooling. The extension itself is unchanged: none of these
packages is part of the bundle. The VSIX is now built with `@vscode/vsce` 4.

- `minimatch` 11.0.10 (#27), used by ESLint and `@vscode/vsce`, pinned with `overrides` (now
  `^11.0.8`): [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw) (high),
  [GHSA-hqmv-qgp3-jx75](https://github.com/advisories/GHSA-hqmv-qgp3-jx75) and
  [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) (moderate).
- `@vscode/vsce` 4.0.0 and `ovsx` 1.3.0 (#28), which drop `cheerio` and with it `css-what` 6.2.2:
  [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4),
  [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942) and
  [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff) (moderate), CSS
  injection and stack exhaustion when parsing untrusted selectors. Both tools need Node.js 22.

## 0.2.8 (2026-12-02)

Security updates of the development tooling. The extension itself is unchanged: neither package is
part of the bundle or the VSIX.

- `cross-spawn` 7.1.2 (#23), used by ESLint:
  [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) (critical), command
  injection on Windows when a batch file is started.
- `glob` 14.0.7 (#23), used by `@vscode/vsce`, pinned with `overrides` (now `^14.0.6`):
  [GHSA-qxr8-q827-836c](https://github.com/advisories/GHSA-qxr8-q827-836c) (moderate), `ignore`
  patterns had no limit on brace expansion (denial of service).

## 0.2.7 (2026-11-23)

Fixes an _Attach to Kiro_ that seemed to load forever: with kubectl in WSL and a kubeconfig whose
credential plugin asks for a sign-in, the notification _Reading pod …_ stayed open without a word,
because kubectl waited for the sign-in and nothing showed it. Checked against Kiro 1.5.11 (VS Code
1.145.0); not yet verified in Kiro.

- **kubectl queries that contact the cluster are visible and can be cancelled.** Reading the pod
  (and, from the command palette, listing namespaces and pods) runs under a notification with a
  _Cancel_ button. What kubectl and its credential plugins write to stderr appears in the
  notification and in the log as it is written, not only after kubectl ends. After 15 seconds the
  notification says that kubectl may be waiting for a sign-in or for the cluster. Cancelling stops
  kubectl and opens no window; it is not reported as an error.
- **Sign-ins of credential plugins are offered with a button.** When kubectl's stderr asks to open
  a page to sign in (Azure's `kubelogin` with a device code, `kubectl oidc-login`, Pinniped, ...), a
  notification names the page and the code and offers _Open in Browser_ and _Copy Code and Open_.
  Only https addresses, or http on this machine (a plugin's callback), are offered, never an
  address in kubectl's own errors, and only for queries kubectl runs here, not for commands in the
  pod.
- **The pod window does the same.** It used to read the pod before its notification appeared, so a
  sign-in there left only the IDE's _Opening Remote..._; now reading the pod is part of the
  cancellable notification _Attaching to pod …_, before anything runs in the pod.
- **Kiro 1.5.11 asks whether to trust a remote** before it starts extensions in it. For windows of
  this extension it named the remote by the whole hex string of the authority. Authorities now carry
  a display name, which Kiro shows instead: `pod <pod> in <namespace>` for pods and
  `dev container <folder>` for containers (when the folder name has only the characters Kiro
  accepts). The name is checked when an authority is read, so a link cannot name another pod;
  windows from earlier versions still open.
- The log names the IDE's own version and its VS Code base (`Kiro 1.5.11`, `VS Code 1.145.0`)
  instead of `Kiro 1.145.0`.

## 0.2.6 (2026-10-31)

Security updates of the development and release tooling. The extension itself is unchanged: none of
these packages is part of the bundle or the VSIX.

- `follow-redirects` 1.16.2 (#19), used by `ovsx`, which the release workflow publishes with:
  [GHSA-mrwp-f3q8-3g9p](https://github.com/advisories/GHSA-mrwp-f3q8-3g9p) (high), credentials
  could follow a redirect to another host.
- `minimatch` 11.0.3 and `glob` 14.0.3 (#20), used by ESLint, typescript-eslint and `@vscode/vsce`,
  pinned with `overrides`:
  [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) (moderate, denial of
  service) and [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) (moderate,
  `AbortSignal` bypass). The files ESLint checks and the files packaged into the VSIX are the same
  as before.

## 0.2.5 (2026-10-30)

- **MCP servers in pods** (#17): attaching to a pod registers MCP servers in Kiro's
  `~/.kiro/settings/mcp.json` there, before the IDE connects. Kiro offers no way for an extension to
  register MCP servers for its agent, so the extension writes that file. Not verified in Kiro yet;
  `scripts/mcp-dummy-server.mjs` shows where Kiro runs them (`docs/TESTING.md`, section 7c).
  - The GitLab MCP server `mcp-gitlab`, when a single-file bundle of it is available
    (`dev.containers.mcpGitlab.bundlePath`, or `mcp/mcp-gitlab.mjs` shipped with a build of the
    extension). The bundle is copied below the IDE server's data folder when it is missing or
    differs, and run by the IDE server's Node, so the pod needs no Node. It is read-only by default
    and starts only when `GITLAB_PERSONAL_ACCESS_TOKEN` is set in the pod. Settings
    `dev.containers.mcpGitlab.enabled`, `bundlePath`, `apiUrl`, `readOnly`, `toolsets` and `env`.
  - Further servers from the new setting `dev.containers.mcpServers`, in the form of Kiro's
    `mcpServers` (for example Confluence with `npx`).
  - Tokens are written only as references to variables of the pod (`${CONFLUENCE_TOKEN}`). An entry
    with something that looks like a secret in plain text (a variable or header named like one, the
    value of a flag such as `--token`, a URL parameter such as `api_key`, a password in a URL) is not
    written. Variables the entries refer to but the pod lacks are named in a notification.
  - Other entries, comments and keys added in the pod are kept, an entry of the same name that the
    extension did not write is never replaced, and servers and keys removed from the settings are
    removed from the pod on the next attach. Nothing is written when nothing changed.
  - A problem is logged and does not stop the connection; a problem with one server does not keep
    the others from being set up.
- Server setup without `flock`: two windows that connect at the same moment no longer both start a
  server where `mkdir` is not atomic, that is, reports success to two processes at once (uutils'
  `mkdir` 0.0.24, for one); the lock is now held only by the run that also creates its owner file.
  A run that finds the lock's holder gone no longer removes the lock that the next run took
  meanwhile.

## 0.2.4 (2026-10-28)

- The settings for programs and paths (`dockerPath`, `dockerComposePath`, `devcontainerCliPath`,
  `serverDownloadUrlTemplate`, `kubectlPath`, `kubeconfigPath`, `kubectlInWSL`, `kubectlWSLDistro`,
  `kubectlWSLBrowser`) now have scope `application`. With scope `machine`, a container or pod
  window ignored the values from the user settings (for example `podman`) and took them from the
  settings inside the container instead. They, and `shareKiroLogin`, are read from the user settings of this
  machine only; such settings in a `devcontainer.json` are reported in the log and not applied.
  **If you use profiles:** these settings are now kept in the settings of the Default profile and
  apply to all profiles. A value you set in another profile is no longer used; set it again (the
  Settings editor now stores it in the Default profile).
- A pod window uses the kubectl path of the Kubernetes extension that it was attached with when it
  does not see that setting, which happens once that extension runs in the window too (the setting
  has scope `machine`). The path is kept on this machine, not in the window's address.
- Forwarded ports no longer cut off the end of a response when the client reads more slowly than
  the container sends, and answer clients that end their side right after the request (also when
  `localhost` in the container resolves to `::1` first and the service listens on IPv4 only).
- Error messages and progress notifications no longer turn `[text](link)` in the output of a
  container, a pod, kubectl or the Dev Container CLI into a clickable link.
- The log masks the values of more variables that usually hold secrets (names with `passphrase`,
  `cookie`, `session`, `jwt`, `bearer`, or ending in `key` or `pat`).
- Server installation in the container:
  - With `wget` instead of `curl`, a download that is redirected to anything but an `https` address
    or a path on the same server fails before the archive is used, as with `curl`. A `wget` that
    does not show where it was redirected (such as Wget2) is refused; install `curl` there.
  - The server's folder in the home directory must belong to the container user; one that someone
    else created (possible where others may write to the home directory) is refused.
  - The connection token is checked before the server starts.
  - Two connections at once no longer remove each other's setup lock. Where `flock` is available and
    works on the file system, it serializes the setup as well, so a setup that was interrupted can
    no longer let two later ones run at the same time. The lock directory is still taken too, so
    windows that still run an older version of this extension wait as before.
  - The Kiro sign-in and the machine settings are written through a new file with an unpredictable
    name, and the settings are private to the user like the rest of the server's folder.
  - The log and error messages show the download address without user name, password and query,
    which can carry the credentials of a private mirror.
- `${release}` is no longer listed as a placeholder of `dev.containers.serverDownloadUrlTemplate`:
  no IDE build provides a value for it, so a template with it always failed. It is now reported as
  an unknown placeholder.
- On Windows, `wsl.exe`, and the Windows browser that sign-ins of kubectl in WSL open, are always
  taken from an absolute system folder, also when `SystemRoot` is empty or not an absolute path.
- At most 200 ports are forwarded at once per window; further requests are refused and logged.
- When the server download from Kiro's download server fails in a container with Alpine Linux or
  32-bit ARM, the message says that Kiro publishes its server for Linux with glibc on x64 and arm64
  only. The README names the glibc version the server needs.

## 0.2.3 (2026-10-28)

- **Sign-ins of kubectl in WSL open in the Windows browser**: web pages that credential plugins
  (`kubectl oidc-login`, `kubelogin`) open go to the Windows default browser, with the certificates
  and sign-ins of Windows, instead of a browser inside WSL. The new setting
  `dev.containers.kubectlWSLBrowser` (`windows` by default, or `wsl`) chooses. A custom `xdg-open`
  in the distribution no longer gets in the way.
- The log of every attach says where sign-in pages open.
- The setup in the README mentions that the extension offers **Enable Remote Support** by itself.

## 0.2.2 (2026-10-28)

- **Several kubeconfig files**: `dev.containers.kubeconfigPath` (and the Kubernetes extension's
  `vs-kubernetes.kubeconfig`) may list several files like `KUBECONFIG` (`;` on Windows and for
  kubectl in WSL, `:` elsewhere). They used to be passed as one `--kubeconfig`, which takes a single
  file, so kubectl found no context at all. Each file of a list is checked on its own.
- **kubectl in WSL** reads kubeconfig paths into its own distribution given as Windows paths
  (`\\wsl.localhost\<distro>\...` or `//wsl.localhost/<distro>/...`, also `wsl$`) as the Linux
  paths they are; a path into another distribution is refused with a message.

## 0.2.1 (2026-10-28)

- Attaching to a pod no longer fails with "current-context is not set" when the kubeconfig has no
  current context: the command palette offers the contexts (and takes the only one without
  asking). When kubectl finds no kubeconfig at all, the message says where it looked and, in WSL,
  names the usual causes (kubeconfig on Windows, `KUBECONFIG` only in `~/.bashrc`, a distribution
  that runs as root). _Attach to Kiro_ in the Kubernetes explorer explains when kubectl has no
  current context, and a window target without a context uses the current one, fixed for the
  connection, instead of kubectl's fallback to `localhost:8080`.
- WSL's own errors get a clear message: a distribution that does not exist names
  `dev.containers.kubectlWSLDistro` and `wsl.exe --list --verbose`; a missing default distribution
  says how to install one; other WSL failures (for example virtualization turned off) show WSL's
  first line and error code. WSL messages are read in UTF-8 (`WSL_UTF8=1`).
- Error messages name the kubectl command that failed (such as `get pods`) and leave out kubectl's
  internal log lines, so a missing credential plugin (such as `kubelogin`) is named. A failure to list namespaces is only answered with the namespace question
  when listing is forbidden; other errors are reported.
- The log names the kubectl, kubeconfig and WSL setting of every attach.

## 0.2.0 (2026-10-27)

- **kubectl in WSL** (Windows): `dev.containers.kubectlInWSL` and `dev.containers.kubectlWSLDistro`
  run kubectl, its credential plugins and kubeconfig inside a WSL distribution, for listing,
  attaching, the connection and port forwarding. The Kubernetes extension's `vs-kubernetes.use-wsl`
  turns it on when the setting is not set. A pod window keeps the WSL distribution it was attached
  with. ([#7](https://github.com/lldeters/DevPod/issues/7))
- A `.cmd` or `.bat` file as `dev.containers.kubectlPath` gets a message that explains why it cannot
  be started, instead of "Install kubectl".
- Verified in Kiro 1.4.26 on Windows: attaching to a pod of a k3s cluster in WSL (Ubuntu 24.04)
  with kubectl in WSL.

## 0.1.0 (2026-10-25)

First public, experimental version.

- Discovery of dev container configurations (`.devcontainer/devcontainer.json`,
  `.devcontainer.json`, `.devcontainer/<name>/devcontainer.json`); **Reopen in Container**,
  **Rebuild Container** (with or without cache), **Reopen Folder Locally**, **Open Container
  Configuration File**, **Show Log** and a status bar menu in container windows.
- Image, Dockerfile and Docker Compose configurations, Features, lifecycle commands and user
  handling through the bundled Dev Container CLI 0.89.0; Docker and Podman.
- A remote authority resolver that installs an IDE server matching the running Kiro build in the
  container and connects to it through a `docker exec` stdio bridge; no port is published on the
  host.
- Extensions and settings from `customizations.vscode` and `customizations.kiro` (including what
  Features contribute); `portsAttributes` / `otherPortsAttributes`; `remoteEnv` for the extension
  host and terminals.
- Port forwarding: `forwardPorts` (also `"service:port"` for Compose) on start, and every port the
  IDE forwards or detects, tunneled to `localhost` only.
- **Attach to Kiro for Kubernetes pods** from the Kubernetes extension's explorer or the command
  palette. Without a writable home directory, the IDE server lives in a private folder
  `devcontainers-kiro-<uid>` in the temporary directory.
- `dev.containers.shareKiroLogin`: asks (by default) whether to copy this machine's Kiro sign-in into
  a container or pod that has none; `always` and `never` decide once.
- Safety: a container or pod window that the extension did not open itself (for example from a
  link) is only resolved after you confirm the folder or pod; paths on network shares are refused;
  the server is downloaded over `https` only; secret values are masked in the log; paths to programs
  and kubeconfig files never come from a workspace. The extension is disabled in untrusted
  workspaces.
- One-time setup of `enable-proposed-api` in `argv.json`, and **Show Diagnostics**, which copies
  the facts needed to analyze a problem (no credentials) to the clipboard.
- Verified in Kiro 1.4.26 on Windows with Docker 29.2.0 (see `docs/TESTING.md`); other hosts and
  configuration styles are covered by automated tests, including real Docker and a kind cluster in
  CI.
