# Changelog

## Unreleased

- Builds again on Swift 6.2+ (Xcode 26 toolchain): the notch legend no longer trips "unable to type-check this expression
  in reasonable time" (#4, fix by @3JMD).
- `install.sh` compiles before touching the installed app, so a failed build keeps your current FleetNotch installed and running.
- Servers reached through a matching `~/.ssh/config` alias (#1), ring names
  and tooltip in the drawer (#2), `install.sh` prints the Claude ring
  `statusLine` line until it is on (#3). Thanks @vvianna.

## 0.3.1

Lighter at rest; builds with older Command Line Tools.
