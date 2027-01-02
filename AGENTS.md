# Project notes

`narrowland` is a zero-dependency TypeScript library on npm. It exports type guards
(`is*`), assertions (`assert*`), `ensure*` functions, error helpers and branded types.
Callers depend on its types as much as on its runtime code, so treat every signature as
public API.

## Verify after each change

Run Node through fnm with `.nvmrc`. All checks must pass before a change is done:

```bash
fnm exec --using=.nvmrc -- pnpm test          # vitest run --typecheck: runtime and type tests
fnm exec --using=.nvmrc -- pnpm typecheck     # tsc --noEmit on src, excludes *.test.ts
fnm exec --using=.nvmrc -- pnpm lint:check    # oxlint, type-aware
fnm exec --using=.nvmrc -- pnpm format:check  # oxfmt
fnm exec --using=.nvmrc -- pnpm knip
fnm exec --using=.nvmrc -- pnpm test:size     # builds dist, then size-limit
```

- CI runs the same checks in `.github/workflows/`: `validate.yml` (lint, format, knip,
  typecheck), `test.yml` (`pnpm test:coverage`) and `size.yml` (`pnpm test:size`).
- `pnpm typecheck` does not check test files. Only `pnpm test` type-checks them, through
  `tsconfig.test.json`.
- The size budgets in `.size-limit.ts` are tight. In December 2026, `ensureString` had 2 B
  of headroom and the `isDefined, isOneOf, isKeyOf` group had 21 B. If a change exceeds a
  budget, raise it in `.size-limit.ts`, state the reason in the PR, and update the README
  "Bundle Size" section.

## Layout

- `src/is/`, `src/assert/`, `src/ensure/`: one layer each, split into `primitives.ts`,
  `existence.ts` and `collections.ts`. `assert` and `ensure` also have `fromPredicate.ts`.
- In each layer, `namespace.ts` holds the namespace interface, and `index.ts` builds the
  namespace object and re-exports the functions.
- `src/brand/`: `Brand`, `Unbrand`, `brand`, `createBrand`.
- `src/errors/`: `raiseError`, `invariant`, and the deprecated callable `ensure()`.
- `src/index.ts`: the only package entry. It lists every public export by name.
- `tsdown.config.ts` bundles `src/index.ts` into ESM and CJS with `.d.mts` and `.d.cts`.

## Layers mirror each other

A guard in `src/is/` has an `assert*` twin and an `ensure*` twin with the same check and
the same type parameters. A change to one must land in all three layers.

- Change the function, its entry in the layer's `namespace.ts`, and its key in the layer's
  `index.ts`. The interfaces repeat every signature by hand, so TypeScript does not keep
  them in sync.
- Export a new function from the layer's `index.ts` and from `src/index.ts`.
- Add tests to the matching `*.test.ts` file and to the layer's `namespace.test.ts`.
- Update the API tables in `README.md`.
- Known gaps: `isPropertyOf` has no twins. `isFalsy` and `isStringLiteral` have no `ensure`
  twin. `assertNever`, `assertFromPredicate` and `ensureFromPredicate` exist only in their
  layer.
- `AssertNamespace` must stay an explicit interface. TypeScript requires an explicitly
  typed reference to call an assertion function (TS2775).
- `const { string } = assert` followed by `string(value)` fails with TS2775. That is a
  TypeScript rule, not a library bug.
- `ensure` is the deprecated `ensure()` function from `src/errors/ensure.ts` with the
  namespace methods added by `Object.assign`. Add new `ensure.*` methods to that object and
  to `EnsureNamespace`.

## Breaking changes

Ship only backward-compatible changes in 1.x. Do not merge a breaking change or a `major`
changeset to `main`.

- **Breaking change**: any change that makes existing caller code fail to compile, even
  with no runtime change. A narrower parameter, a stricter constraint, or a different
  predicate type all count.
- Raising the minimum TypeScript version is a breaking change. `package.json` declares no
  floor. The shipped declarations use `const` type parameters, which need TypeScript 5.0.
  The 1.7.0 changelog says support for TypeScript below 6.0 was dropped. Ask the maintainer
  before you use a newer TypeScript feature, such as `NoInfer` (5.4), in a public signature.
- Renaming an error `name` (`AssertionError`, `EnsureError`, `BrandError`) is breaking.
  The README documents these names, so callers can match on them.
- v2.0.0 is reserved for removing the APIs marked "will be removed in v2.0.0". Find them
  with `rg -n "@deprecated|FIXME" src`. `src/ensure/namespace.ts` lists the v2 steps for
  `ensure`.
- A `major` changeset on `main` makes the release workflow open a 2.0.0 version PR. That
  would spend v2.0.0 without the planned cleanup. Collect breaking changes on a separate
  branch until the maintainer plans the v2 release.
- Prefer a deprecation path: keep the old form compiling, mark it `@deprecated`, and point
  to the replacement. A deprecated overload can keep an old call form valid.
- Before you call a type change compatible, compile these caller patterns against it:
  - a generic caller: `<T extends object>(x: T) => guard(x)`
  - explicit type arguments: `isObject<User>(x)`
  - readonly inputs, and mutation of returned values: `ensureArray(ro).push(item)`
  - use as a callback: `values.filter(isString)`
  - `any` input, such as the result of `JSON.parse`

## Type tests

Type tests are part of the contract. They live in the same `*.test.ts` files as runtime
tests, and `pnpm test` runs both.

- Use `expectTypeOf(x).toEqualTypeOf<T>()`. Loose matchers miss `any` leaks and extra
  `& object` intersections.
- Test the else branch of every narrowing, not only the true branch.
- For code that must not compile, put `// @ts-expect-error -- <reason>` on the exact line
  that must fail. An unused directive fails the run.
- Use a fresh variable for each case. An assertion narrows a shared variable for the rest
  of the scope and can hide the result of later cases.
- Give every fixed type bug a regression test that fails on the old signature. Confirm it
  by reverting the fix temporarily and running `pnpm test`.

## Type pitfalls in this codebase

- A `Record<PropertyKey, unknown>` constraint rejects interface-typed values, because an
  interface has no implicit index signature. Use `object`.
- `any & object` is `any`, so a predicate like `Exclude<T, X> & object` leaves `any`
  unnarrowed. Detect `any` explicitly with `0 extends 1 & T`.
- A predicate type must be assignable to the parameter type (TS2677). Wrap it in
  `Extract<..., T>`.
- When a caller passes an overloaded function as a callback, TypeScript uses the last
  overload. Put the general `unknown` overload last.
- A guard that takes `value: unknown` and a caller-chosen `T`, such as
  `isObject<T>(value: unknown): value is T`, is an unchecked cast.
- `isPropertyOf` catches key typos through TypeScript's weak-type check against
  `Partial<Record<K, unknown>>`. A looser constraint removes that check without any error.
- A deferred conditional type in a parameter, such as `obj: K extends keyof T ? T : never`,
  rejects generic callers, because TypeScript cannot resolve it while `T` is generic.
- A type predicate cannot be one-sided. If a guard checks more than its type says, the else
  branch is wrong. Examples: `isNonEmptyString`, finite-only `isNumber`, `isTruthy` on a
  plain `number`. Document such limits in JSDoc.

## Comments and JSDoc

- Every public function has JSDoc. It states behavior the signature does not show, not the
  signature itself. Examples: `isObject` also accepts `Map`, `Date` and class instances;
  `isNumber` rejects `NaN` and `Infinity`.
- A `@deprecated` tag names a non-deprecated replacement and the version that removes it.

## Lint and format

- `oxlint.config.ts` bans `any`, non-null assertions, unnecessary type assertions and
  `console`. Lint runs type-aware.
- A disable comment needs a one-line reason:
  `// oxlint-disable-next-line typescript/no-explicit-any -- <reason>`.
- If a test cast drives generic inference, replace it with explicit type arguments. Do not
  keep the cast. PR #66 fixed 21 flagged casts this way.
- `oxfmt` formats TypeScript only. It ignores Markdown and YAML.
- The pre-commit hook runs `oxfmt` and `oxlint --fix` on staged `src/**/*.ts` files.

## Releases

Releases use Changesets and `.github/workflows/release.yml`.

- Add a changeset with `pnpm changeset` to every PR that changes the published package.
  Use `minor` for a new API and `patch` for a fix. Do not use `major` on `main` (see
  Breaking changes).
- Write the changeset for callers: what changed and how it affects their code.
  `CHANGELOG.md` shows the style.
- On each push to `main`, `changesets/action` opens or updates the PR
  "chore(release): version packages". Merging that PR publishes to npm.
- npm publishing uses OIDC trusted publishing. There is no `NPM_TOKEN`.
- Do not edit `version` in `package.json` or `CHANGELOG.md` by hand.
- Dependabot PRs carry no changeset, so they do not trigger a release.

## Consumers

The known consumers, `marekhonzal.com` and `zebabu`, import named functions from the
package root. Test their call patterns first when you change one of these signatures:

- `ensureDefined(value, message?)`: the most used function, with about 20 call sites.
- `isDefined(value)`, and `isObject(value)` on `unknown` input.
- `isPropertyOf(field, isString)` with a non-literal `field: string`.
- `isKeyOf(value, record)` with a generic record type parameter
  `const M extends Record<string, () => string>`, and with a concrete `as const` object.

## Commits and PRs

- Commit messages follow Conventional Commits. `commitlint` checks them in the
  `commit-msg` hook.
- Keep one topic per PR. Include its changeset, tests and README updates in the same PR.
