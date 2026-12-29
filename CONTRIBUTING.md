# Contributing

## The shared repo

`client` and `server` both have `shared` as a submodule. Clone them with `--recursive`, or run `git submodule update --init` after.

If you change something in `shared`:

1. Send that change to the `shared` repo first.
2. Build the client and the server with it.
3. Send a change to each one that needs the new version.

## Testing

- **server:** run the test scripts in `tools/`, the readme lists them.
- **client:** there's no test for what happens in the game. Tell me which game version you tried, and if a second PC was on the server.
- **plugins:** `tools\check_plugin_types.ps1 <plugin>`
- **website:** `bun run typecheck` and `bun run check-docs`

## Comments about docs/NN

Lots of comments say things like `docs/04` or `docs/18 "World"`. Those are my own notes and they aren't public, same with `Plugins-Plan.md`, `Bugs.md`, `contuine/` and `tools/re/`. If you need to know what one of them says, ask.
