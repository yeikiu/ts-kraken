# Contributing to ts-kraken

Thanks for helping out! Bug reports, fixes and new ideas are all welcome.

## Before you start

- **Found a bug?** [Open an issue](https://github.com/yeikiu/ts-kraken/issues) with the request you sent, what Kraken answered and what you expected.
- **Planning a bigger change?** Open an issue first so we can agree on the approach. Small fixes can go straight to a pull request.
- **Never post your Kraken API key or secret**, not even in logs or screenshots.
- **Found a security problem?** Leave the details out of the public issue and ask for a private channel.

## Set up

You need Node.js 22.20 or newer.

```bash
git clone https://github.com/<your-user>/ts-kraken.git
cd ts-kraken
git checkout develop
npm ci
npm run build
```

| Folder | What's in it |
| --- | --- |
| `src/api`, `src/types` | The library: REST and WebSocket v2 clients, and their types |
| `src/repl` | The `npx ts-kraken` command line |
| `playground_node` | Small scripts to try the library in Node.js |
| `playground_web-ui` | The web playground (Svelte), not part of the npm package |

`docs/` and `.ci_badges/` are generated automatically. Please don't edit them by hand.

## Try your changes

```bash
npm run watch:node     # runs playground_node/public_playground.ts when src changes
npm run watch:repl     # the command line, reading credentials from .env
npm run watch:web-ui   # the web playground, on http://localhost:5173
```

There is no automated test suite yet, so please test against the live Kraken API and tell us in the pull request what you ran and what came back. Public endpoints need no credentials. If you test private ones, use an API key with the fewest permissions possible.

## Before you open the pull request

- `npm run build` passes. It type-checks, lints and fixes formatting where it can.
- If you touched the web playground, `npm run check` passes inside `playground_web-ui`. Run the root build first, because the playground uses the local package.
- If you changed an API type, link the matching page of the [Kraken API docs](https://docs.kraken.com/api/).

## Open the pull request

- **Target `develop`**, not `master`.
- Keep it to one topic, and mention the issue it solves.
- Add yourself as contributor to its [readme section](README.md#-acknowledgments).
- Leave "Allow edits by maintainers" ticked, so small touches don't need another round.
- **Don't bump the version or edit `CHANGELOG.md`.** The maintainer does both before merging.

Pull requests are squashed into a single commit when merged, and you stay as its author.

## License

ts-kraken is released under [CC0 1.0](LICENSE). By contributing, you agree to release your work under the same terms.
