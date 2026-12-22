# Happy-5/actions

Retired on 22 Dec '26. This repo held three JavaScript actions: `no-auto-pr-title`, `pr-description`
and `rubocop-annotate`. No Happy-5 workflow had called any of them since Nov '21, and the
`node_modules` they ran from never received a Dependabot fix, so they were removed. The last
version is at [36deac0](https://github.com/Happy-5/actions/tree/36deac0edeaa5de2d4fb2c52a3c82780337323f9).

## Adding a JavaScript action here again

Dependabot edits only `package.json` and `package-lock.json`, never a committed `node_modules/` or
`dist/`. A new action needs all three of these:

- `runs.using: node24` and `runs.main: dist/index.js` in its `action.yml`.
- `dist/index.js` built with `npx @vercel/ncc build index.js -o dist`, with `node_modules/` kept
  out of git.
- A workflow that rebuilds `dist/` on every pull request and fails on a diff, so a Dependabot bump
  can't merge without the code the runner loads.
