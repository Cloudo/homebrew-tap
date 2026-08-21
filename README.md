# cloudo/homebrew-tap

Homebrew formulas for my own tools.

```bash
brew install cloudo/tap/cburn
```

Since Homebrew 6.0 a non-official tap is loaded only once it is trusted, so a `brew tap`
followed by the short name stops with `Refusing to load formula ... from untrusted tap`.
The fully qualified name trusts that one formula and taps the repository on the way;
`brew trust cloudo/tap` is the other door, and it trusts everything this tap will ever hold.

## cburn

A local speedometer for Claude Code token spend - the dashboard, the advisor and the
menu-bar application. The source lives in [cloudo/cburn](https://github.com/cloudo/cburn).
