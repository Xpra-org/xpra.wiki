# Reporting Bugs

> A focused checklist for creating reports that can be reproduced and fixed
> quickly.

## LLMs

Feel free to use AI to assist in debugging issues, but please avoid generating wall-of-text.

## Before opening an issue

You can use the built-in bug reporting tool from the system tray to collect data, press
`Alt+Shift+F3`, or run:

```shell
xpra bug-report
```

On Microsoft Windows, you can also launch `Bug_Report.exe`.

Whenever possible, include a
[minimal reproducible example](https://stackoverflow.com/help/minimal-reproducible-example).
The advice in
[How to Ask Questions the Smart Way](https://www.catb.org/esr/faqs/smart-questions.html#beprecise)
is also useful when describing technical problems.

## What to include

### Environment

- Full operating-system details for both client and server.
- Full Xpra version and how it was installed.
- Desktop environment and window manager, when applicable.
- Non-standard details such as multiple screens, unusual resolutions,
  virtualization, or access through VNC or RDP.
- Network type and bandwidth constraints—for example, local, LAN, or DSL.
- Relevant environment variables, such as `%PATH%` on Windows or `$PATH` and
  `$LD_LIBRARY_PATH` on Linux.

### Reproduction

- Full command lines used on both client and server.
- Exact steps needed to reproduce the problem and whether it happens reliably.
- Whether this is a regression and, if so, when it started.
- Whether related or similar issues already exist.
- Whether it affects every picture encoding.
- Whether disabling audio, OpenGL, clipboard, or other features changes it.
- Whether reconnecting or using a different client or operating system helps.
- Any other unusual behavior observed at the same time.

### Diagnostics

- Changes from the default configuration, as shown by `xpra showconfig`.
- `xpra info` output for the affected session.
- The server log or console output when no log file is used.
- Relevant log sections with enough surrounding context—not just the final
  error, and not necessarily the entire file.
- Results from the [debugging guide](./Debugging), when applicable.

> [!WARNING]
> Do not use temporary pastebin services for diagnostic data. Attach files or
> paste formatted excerpts directly into the issue so the report remains
> useful later.

## Prefer exact output

Paste the commands and their results instead of using descriptions such as “the
latest version,” which changes across platforms and repositories. For example:

```console
$ rpm -qa xpra
xpra-8.0-10.r43697.el9.x86_64
$ xpra --version
xpra v8.0-r43697 (g0543b868e9) beta
```

The required information varies by subsystem. For example, keyboard issues have
their own [debugging guidance](https://github.com/Xpra-org/xpra/blob/master/docs/Features/Keyboard.md).

---

[← Wiki home](./Home) · [Open a bug report](../issues/new/choose) · [Debugging](./Debugging)
