# crible

**A permanent test bench for AI models, local first, on your own jobs.**

> Status: design stage. Nothing here is usable yet.

*Crible* is French for *sieve*. Each time a trusted publisher releases a model, crible answers one question:
does it beat the one you use today, on **your** work and **your** hardware?

## How it works

1. **Watch** trusted publishers for new releases. Nothing is exposed to the Internet.
2. **Quarantine** every download: pinned revision, checksums, chat template check, no repository code executed.
3. **Smoke test**: does it load, how fast is it, can it call a tool?
4. **Run your labs** in containers with no network, several times.
5. **Score with code**, not opinions. Breaking a rule or inventing evidence disqualifies a model.
6. **Tell you what matters**: "new champion for this job", on Slack or elsewhere.

## Labs

A *lab* is a versioned set of tasks for one job: incident response, detection engineering, agent orchestration,
or anything you do. Labs are plain folders: instructions, a container, a verifier, a reference solution. Tasks
follow the open [Harbor](https://docs.harborframework.com/tasks/overview) format.

**Your labs stay yours.** They live outside this repository. Each one declares how sensitive its data is, and
crible refuses to send it anywhere that level does not allow.

## Built for agents too

The documentation is written so that your coding agent can read it, interview you about your work, and create a
valid lab. That guide ships with the first release.

## Principles

- Local first; cloud models are optional and capped by a budget.
- A tested model is untrusted code: it never touches your machine, only its container.
- Every score can be replayed, and every claim points to evidence.

## License

Copyright 2026 fCbtn. Licensed under the [Apache License 2.0](LICENSE).
