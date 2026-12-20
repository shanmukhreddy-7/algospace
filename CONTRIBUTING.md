# Contributing to AlgoSpace

We welcome reproducible bug reports, correctness improvements, accessibility fixes, documentation, and new educational examples.

## Start here

1. Search existing issues, then open an issue describing the change and expected learning benefit. Discuss substantial new features before implementing them.
2. Fork and clone the repository; create a focused branch from main.
3. Use Node.js 22.13+ and npm. Install with `npm ci --include=dev --include=optional` and run `npm run dev:next`.
4. Keep animation and algorithm logic separate. Preserve snapshot immutability, input validation, keyboard access, reduced motion, and existing behavior.
5. Add regression tests for algorithm or input changes. Run `npm test`, `npm run lint`, `npm run build:next`, then `npm run typecheck`.
6. Open a pull request explaining the problem, implementation, verification, and limitations. Include screenshots for UI changes when appropriate. Do not include secrets or student records.

For a new algorithm, document the assumptions, pseudocode, complexity, termination/trace bounds, and reference correctness tests. Do not claim educational accuracy without testing.

Use only code/assets you have permission to contribute; identify third-party material and preserve notices. By submitting original contributions you agree to their distribution under this project's MIT license. Be respectful and constructive.
