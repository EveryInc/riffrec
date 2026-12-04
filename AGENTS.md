# Riffrec

A React package that records product feedback sessions (screen, voice, clicks, network, console) into files an agent can read. The package is in `src/`, the experimental desktop preview in `desktop/`, a runnable example in `examples/live-demo/`.

## Checks

Run from the repository root:

```sh
npm ci
npm test            # vitest
npm run typecheck   # tsc --noEmit
```

The desktop preview has its own `npm test` and `npm run typecheck` in `desktop/`. No workflow runs these on a pull request yet, so paste the output in the pull request.

## Contributing from outside

Before starting work here, read `welcome` in compound.yaml
on the main branch. If your kind of work is
not listed there, stop.

Work that a teammate asked you for directly is not from outside.

## Feedback

Feedback on Riffrec arrives as GitHub issues. `.compound-engineering/config.yaml` lists them as a source for Compound Engineering's `/ce-sweep`, read only. A Riffrec recording of a problem is the best report: `/ce-riffrec-feedback-analysis` turns the zip into a bug report or requirements.
