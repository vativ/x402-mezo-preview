# x402-mezo-preview

Preview / hackathon distribution of [`@x402/*`](https://github.com/x402-foundation/x402) with full Mezo support, built for the Mezo hackathon.

Two things live here:

### 1. Preview tarballs of `@x402/*` with Mezo support

Tarballs are published as [GitHub Releases](https://github.com/vativ/x402-mezo-preview/releases). Each release includes full install instructions — copy the `dependencies` and `pnpm.overrides` blocks from the release notes into your app's `package.json` and run `pnpm install`.

Latest: [**v2.10.0-mezo.5**](https://github.com/vativ/x402-mezo-preview/releases/tag/v2.10.0-mezo.5) — Mezo hackathon preview.

### 2. Reference demo apps using those tarballs on Mezo Testnet

Full working x402 apps wired against the preview tarballs and the Mezo Testnet facilitator at `https://facilitator.vativ.io`. Fork as a hackathon starter template.

- [`apps/humor`](apps/humor) — joke paywall demo: Express server with a paywalled `GET /joke` at 0.001 mUSD + reference `@x402/fetch` client. See its [README](apps/humor/README.md) for quickstart.

## Canonical upstream

Canonical `@x402/*` lives at [x402-foundation/x402](https://github.com/x402-foundation/x402). Once `@x402/paywall` v2.11.x ships on npm with full Mezo support, this preview is no longer needed — switch consumers to canonical.

## License

MIT — see [LICENSE](LICENSE).
