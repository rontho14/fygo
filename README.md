# fygo

fygo will check that Go code does what a human-approved spec says, with machine-checked proofs in Lean. The code it targets is mostly written by AI agents. The spec is written in Go syntax and shown in plain language, so the person approving it never has to read Lean.

**Status: research. There is nothing to install yet.** The first step compares existing Go-to-Lean tools (Goose and Perennial, go2lean) on small cases before any of the tool is built.

## What a verdict will mean

Every verdict says what it rests on: which spec, which model of Go, which assumptions, and which checks ran. If something could not be proved, the tool says "unknown" and gives a Go test that reproduces what it found, never a softer "probably fine".

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
