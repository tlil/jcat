# jcat

A tiny, cross-platform Blood utility that reads JSON5-compatible input and emits
formatted JSON.

It follows the UNIX philosophy: it does one thing, composes with pipes and file
redirection, and leaves invalid input unchanged so it can be used in forgiving
formatting workflows.

## Install

Download the binary for your OS and architecture from the
[latest release](https://github.com/tlil/jcat/releases/latest). Rename it
`jcat` (`jcat.exe` on Windows) and put it on your `PATH`. On macOS and Linux,
run `chmod +x jcat` after downloading. No Blood installation is needed to run it.

## Quick Start

```sh
# Format JSON5 from stdin as JSON
printf '{// comment\nname: "jcat", values: [1, 2,],}\n' | jcat

# Read from a file
jcat config.json5

# Validate the output with jq
jcat config.json5 | jq -c .
```

## Behavior

- `jcat` reads the first filename argument, or stdin if there are no arguments.
- Comments, single quotes, unquoted ASCII identifiers, trailing commas,
  hexadecimal integers and signed decimals are supported.
- Output uses two spaces per level and sorted object keys. The last value
  wins for repeated keys.
- If the input cannot be formatted as JSON (including `NaN` and `Infinity`),
  `jcat` prints the original bytes and exits successfully.
- Both formatted and unformatted output get a final newline.
- If reading input fails, the error is printed to stderr and the command exits non-zero.

## Development

Install [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25)
and Clang 16 or newer. On Linux or Apple silicon macOS, `.agents/setup`
installs the pinned compiler if needed; add `$HOME/.blood/bin` to `PATH`.
For Windows, see [Blood's Windows prerequisites](https://github.com/anomalyco/blood/blob/v0.0.25/docs/windows-bootstrap.md).

```sh
blood check
blood lint
blood test
blood build --release -o jcat
printf '{name: "jcat", values: [1, 2,],}\n' | ./jcat | jq -c .
```

## Releases

Pushes to `main` run tests, build binaries for Linux, macOS, and Windows, and
create a GitHub release named `<YYYY-MM>-<short-sha>` with the built binaries
attached.

## License

MIT
