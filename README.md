# CMake Companion

Syntax highlighting, known-command highlighting, and an unmatched-paren
inspection for `CMakeLists.txt`/`*.cmake` files.

![CMake Companion: CMake highlighting and paren errors, with no license to activate](docs/media/hero.gif)

Each feature on its own:
[Highlighting](docs/media/01-highlighting.gif) ·
[Paren errors](docs/media/02-paren-errors.gif)

## Why it exists

CMake files build the whole project, yet a typo in them shows up only when
CMake fails at configure time. This plugin adds syntax and known-command
highlighting and an unmatched-parenthesis inspection for `CMakeLists.txt`
and `*.cmake` files, so the mistake is visible while you type.

## Why built this way

- **No licensing code at all.** No `LicensingFacade` check, no upsell
  notification, no background licensing calls -- there is nothing here
  that can fail with "License not found" or "Access Denied" because there
  is no license gate to fail.
- **Hand-rolled lexer** (`CMakeLexer`), the same pattern I already use in `nginx-companion` and `graphql-companion`: CMake's
  syntax is small and stable enough that a manual scanner is simpler than
  wiring up a full grammar for it, and a small, well-tested lexer is much
  less likely to slow the editor down than a heavier general-purpose
  parser running on every keystroke.
- **Opt-in by filename/content, not by hijacking every text file.**
  `CMakeLists.txt` and `*.cmake` are matched directly; anything else needs
  two independent content hints (`project(`, `add_executable(`, etc.)
  before this plugin claims it.
- **Proactive `FileTypeIdentifiableByVirtualFile` + `order="first"`.**
  `nginx-companion` needed a real 5-round investigation to discover that a
  bundled `FileTypeIdentifiableByVirtualFile` implementation (e.g.
  TextMate) always wins a naive `FileTypeDetector`-only registration,
  regardless of specificity. Applied here from
  the first version instead of rediscovering the same bug.
- **The "unmatched parenthesis" inspection is a pure function over the
  lexer's token stream** (`CMakeParenChecker`), not a PSI walk -- directly
  unit-testable, and the same off-EDT-friendly, allocation-light approach
  as the lexer itself.

## Usage

Open or create a `CMakeLists.txt`/`*.cmake` file. Known commands
(`add_executable`, `target_link_libraries`, `find_package`, etc.) are
highlighted when followed by `(`; comments, strings, and `${VAR}`
references get their own colors; an unmatched `(` or `)` is flagged as a
real error, not just a bracket-matching hint.

## Support

- **Bugs and feature requests:** [GitHub Issues](https://github.com/GapHunterLabs/cmake-companion/issues)
- **Questions, or custom rules for a team's codebase:** **contact@gaphunterlabs.com**
- **Security vulnerabilities:** report privately as described in [SECURITY.md](SECURITY.md), not in a public issue.
- **Privacy and network behavior:** [PRIVACY.md](PRIVACY.md)

## Development

```
./gradlew test           # unit tests
./gradlew buildPlugin    # generates build/distributions/*.zip
./gradlew verifyPlugin   # checks compatibility against real IDEs
```

## License

Apache-2.0. See `LICENSE`.
