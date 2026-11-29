# Sutura Demo

Five small CI failures for evaluating Sutura’s repair decisions.

[![Fixture CI](https://github.com/juan294/sutura-demo/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/juan294/sutura-demo/actions/workflows/ci.yml)

[Sutura](https://github.com/juan294/sutura) checks whether a proposed fix really solves a failed CI run. The cases cover code repair, flaky tests, a misleading green run, and an upstream dependency incident.

<a href="https://chapa.thecreativetoken.com/u/juan294"><img src="https://chapa.thecreativetoken.com/u/juan294/badge.svg" alt="Juan González’s Chapa impact badge" width="100%" /></a>

## Get started

See the [Case Lab](https://github.com/juan294/sutura/tree/develop/packages/case-lab) for the visitor flow. Each case has a labeled deterministic replay. Live runs require the public-demo gate to be enabled.

To run the clean fixture locally, use Node.js 22 or later and pnpm 10.

<!-- setup-check -->
```bash
pnpm install --frozen-lockfile
pnpm test
```

## Documentation

- [Case matrix, pinned workflows, and safeguards](docs/case-lab.md)
- The fixture also provides `pnpm run typecheck`, `pnpm run lint`, `pnpm run test:break-matrix`, and `pnpm run verify:readme`.

## License

[MIT](LICENSE)
