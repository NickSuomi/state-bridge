# State Bridge
<!-- github-readme-standard: full -->

State Bridge is a developer-only Chrome extension for copying selected browser storage from one tab into a controlled debugging target, usually localhost.

## What is State Bridge?

State Bridge helps reproduce a production-only bug locally without manually repeating the same login and setup flow. It captures `localStorage` and `sessionStorage`, then applies the latest snapshot to a chosen target tab.

It is a debugging tool, not an end-user extension.

## Why State Bridge?

- A bug can depend on browser state that is expensive to recreate manually.
- A captured state needs a deliberate route to a local or approved development target.
- Storage transfer can contain sensitive values, so writing must be protected by an allowlist and explicit override.

## How it works

1. Open the source tab and capture `localStorage` and/or `sessionStorage`.
2. Open the target tab, usually a local development environment.
3. Apply the latest snapshot.
4. State Bridge writes the chosen storage values into the target origin and reloads the tab.

Snapshots can also be exported as versioned JSON and imported by another developer.

## Quick start

### Requirements

- Node.js
- `pnpm`
- Chrome or another Chromium-based browser

### Install locally

```sh
pnpm install
pnpm build
```

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Select **Load unpacked**.
4. Choose this repository's `dist/` directory.

### First debugging flow

1. Open the source tab and select **Capture**.
2. Open the local target tab, for example `http://localhost:3000`.
3. Select **Apply**.
4. If the target is outside the allowlist, review the warning before using an explicit override.

## Safety model

- Apply targets are guarded by an allowlist and explicit override.
- The extension does not copy cookies, IndexedDB, or in-memory application state.
- Exported snapshot files contain raw storage values and may contain secrets or personal data.
- Use only in development/debugging flows and only with tabs you control.
- Broad host permissions are intentional for cross-origin debugging; review them before use.

## Known limitations

- Cookies, IndexedDB, and in-memory application state are not transferred.
- The extension is not published to the Chrome Web Store.
- The tool does not make a shared snapshot safe to transmit; users remain responsible for its contents and recipient.

## Verify

```sh
pnpm typecheck
pnpm test:unit
pnpm test:e2e
```

For local development:

```sh
pnpm dev
```

`pnpm test:e2e` launches a dedicated Chromium instance with the unpacked extension; it does not use the daily browser profile.

## Troubleshooting

**Target is blocked** — open Options, add an approved allowlist rule such as `localhost` or `127.0.0.1`, save it, then retry. Use explicit override only after reviewing the target.

**Changes do not appear after a rebuild** — reload the unpacked extension in `chrome://extensions` before testing again.

## License

State Bridge is licensed under [MIT](LICENSE).
