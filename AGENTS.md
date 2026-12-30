# Agent Notes

## Project Shape
- `package.blood` pins the Blood compiler and selects `jcat.main`. No package dependencies.
- `src/main.blood` reads the first filename argument or stdin and writes one final newline. Read failures go to stderr with status 1.
- `src/tokens.blood` and `src/json5.blood` parse JSON5-compatible bytes. `src/render.blood` writes two-space JSON with sorted object keys. Formatting failure prints the original bytes, not a diagnostic.
- `src/main_tests.blood` exercises the formatter and CLI with Blood's environment, filesystem and stdio test layers.

## Commands
- `blood check` and `blood lint` for static checks.
- `blood test` for all tests or `blood test -k 'invalid input'` for a subset.
- `blood build --release -o jcat` overwrites the local CLI binary.
- Smoke test: pipe JSON5 into `./jcat` and validate JSON with `jq -c .`.

## GitHub Workflow
- `.github/workflows/build.yml` tests and builds Linux, macOS and Windows binaries for amd64 and arm64. Pushes to `main` publish `<YYYY-MM>-<short-sha>` releases.
- When changing the toolchain pin, update the installer checksums in `.agents/setup` and the Windows setup step.
