# Tests Harness Staging

This directory exists to host external test harnesses and fixtures that exercise the read-only sources inside `../extracted/`.

## Rules
- Do not copy or modify code inside `extracted/`; import it as modules or interact through CLI entry points where possible.
- Keep each harness self-contained and clearly labeled with the target subsystem (Angular front end, Laravel back end, Rainclock Python).
- Document assumptions and expected inputs/outputs so future agents (and eventually Jarvis) can replay the tests deterministically.

## Getting Started
- Await the initial tarball extraction before creating harnesses so paths stay accurate.
- Use virtual environments or containerized tooling if additional dependencies are required; never modify the mirrored project dependencies directly.
- Capture test results or notes back in `docs/` or `alignment.md` as appropriate.
