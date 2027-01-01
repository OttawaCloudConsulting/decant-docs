---
icon: decant/guide
---

# Report a bug

Decant Desktop and the Decant Server web console include a **Report a bug** page that prepares basic diagnostic details so you can report a problem without exposing private data.

**Do not report security vulnerabilities as bugs.** Use [private vulnerability reporting](https://github.com/OttawaCloudConsulting/decant-server/security/advisories/new) instead. That includes any package Decant served when policy should have blocked it.

## Open the bug report page

You can open **Report a bug** from several places in the console:

- **Sidebar footer:** **Report a bug** at the bottom of the left sidebar on every page.
- **Settings:** **Report a bug** next to the **Settings** heading.
- **Request lookup:** **Does this decision look wrong? Report a bug** below the decision panels on a request page.
- **macOS application menu:** **Report a Bug…** under **Settings…** in Decant Desktop.

Any signed-in user on Decant Server has access to **Report a bug**, including an account with no assigned role. The feature is not shown on the sign-in page.

You can also open the [GitHub bug report form](https://github.com/OttawaCloudConsulting/decant-server/issues/new?template=bug.yml) directly without using the app. Blank issues are turned off on the repository.

## Review what is sent and when

Opening **Report a bug** loads a review page with editable text boxes: **Decant edition**, **Decant version**, **Environment**, and—when opened from a request page with a decision—**Package decision**. A read-only box shows the exact link that will open.

The page gives you five controls: **Remove all details**, **Copy diagnostics**, **Open on GitHub** (shown as **Open tracker** when a server administrator redirects reports to an internal tracker), **Copy link**, and **Cancel**.

Nothing leaves Decant until you open the link. When an administrator sets an internal tracker, its link carries no details. With the default GitHub destination, keep these points in mind before opening the link:

- Opening the link sends whatever text is in the boxes to GitHub inside the web address (Uniform Resource Locator (URL)), even if you never submit the issue.
- Those details stay in your browser history and may appear in proxy logs.
- Decant has no GitHub account or token and never submits an issue for you. Submitting requires your own GitHub account.
- Submitted issues are public, and any files you attach become public as soon as they upload.

If the link would be longer than 2,048 characters, Decant puts only **Decant edition** and **Decant version** in the link and asks you to select **Copy diagnostics** and paste the remaining details into the form.

On GitHub, **Decant edition**, **Decant version**, **What happened**, **What you expected**, and **Steps to reproduce** are all required (so if you select **Remove all details**, you must fill in edition and version yourself), along with a checkbox confirming you removed private data and that this is not a security vulnerability. **Ecosystem**, **Area**, **Logs**, and **Additional context** are optional.

## What Decant includes and leaves out

### Environment box

What appears in **Environment** depends on whether you use Decant Desktop or Decant Server, and on your role on Decant Server:

- **Every user:** the configured ecosystems with their vulnerability advisory state, plus advisory age when known (container image and Helm ecosystems show a state only).
- **Decant Server users (all roles):** the local password sign-in mode (`all`, allowing password sign-in for all local accounts, or `break_glass_only`, limiting password sign-in to the emergency administrator account) and the number of configured OpenID Connect (OIDC) sign-in providers.
- **Decant Server administrators and all Decant Desktop users:** operating system (a Linux server, including the container, reports only the kernel name and version, such as `Linux 6.8.0`; a server binary on macOS or Windows reports that system's version), processor architecture, image scanner (Trivy) state and—when known—its database build time (included only when image scanning is set up), default failure mode (whether Decant serves or refuses downloads when advisory data is incomplete), and the count of report-only repositories (repositories where Decant logs policy decisions without blocking downloads).
- **Last line:** your browser and version on Decant Server (or `unknown` if unrecognized), or the embedded web engine and version on Decant Desktop (`WKWebView` on macOS, `WebKitGTK` on Linux, or `WebView2` on Windows).

On Decant Server, the server decides which lines to return based on your account role; it does not rely on the browser to hide administrator details.

### Package decision box

When you open **Report a bug** from a request page, **Package decision** holds whichever of the recorded and current decisions is available using fixed labels only (the box is omitted when neither is available)—for example:

```text
Recorded: block, rule, rule_block, enforced
Current: allow, baseline, no_findings, enforced, data complete
```

A decision that was only logged without blocking says `report-only` instead of `enforced`.

### What Decant never collects

Decant never fills in package names or versions, repository names, request identifiers (IDs), rule names, user names, host names, network addresses, upstream or public URLs, OIDC provider names, credentials, logs, or error text.

That promise covers only what Decant puts in the boxes. Before you paste errors, commands, logs, or screenshots into a public issue, replace request IDs, private package names, internal URLs, credentials, and home-directory paths.

## Find logs on each platform

Decant writes logs to standard error only. There is no application log file and no debug log level.

- **Decant Server:** copy the container or service output. For a container, run `docker logs NAME`.
- **macOS (Decant Desktop):** start the app from a terminal to read standard error:

    ```sh
    /Applications/Decant.app/Contents/MacOS/Decant
    ```

    For a failed app update, read `~/Library/Caches/Decant/update.log`.
- **Linux (Decant Desktop):** start the AppImage from a terminal to read standard error. For a failed app update, read `$XDG_CACHE_HOME/decant/update.log` (default `~/.cache/decant/update.log`).
- **Windows (Decant Desktop):** the app has no console output and writes no log.

On macOS and Linux, `update.log` is written only by the step that replaces and reopens the app; download or verification failures appear in **Settings** and may leave nothing in the log.

Log lines contain package paths, request IDs, account names, and home-directory paths. Replace those details before pasting logs into a public bug report.

## Configure or disable bug reporting on Decant Server

On Decant Server, administrators control **Report a bug** with the top-level `bug_report_url` key in the configuration file (`/etc/decant/config.json` in the container). Changing `bug_report_url` requires a restart.

| Value of `bug_report_url` | Behavior |
| --- | --- |
| Omitted or `""` (default) | **Report a bug** opens the public GitHub bug report form with the reviewed details in the link. Set `"off"` instead to disable bug reporting. |
| An absolute `http` or `https` URL (Hypertext Transfer Protocol or Hypertext Transfer Protocol Secure) with a host and no user name or password, such as `"https://tracker.example.com/new"` | **Open tracker** opens that exact URL with no details added; every signed-in user can see it. The review page keeps **Copy diagnostics** so users can paste details manually, and nothing is sent to the public GitHub board. |
| `"off"` | All **Report a bug** links disappear, and both the review page and its `/api/v1/bug-report` Application Programming Interface (API) route are disabled. |
| Any other value | Decant refuses to start and logs an error naming `bug_report_url`. |
