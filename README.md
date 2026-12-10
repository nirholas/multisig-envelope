# Multisig Envelope

Multisig Envelope is a static browser tool that wraps size-model lines you type (the default text is proofBytes, publicInputsBytes, signatures, accounts, instructionBytes) in a SHA-256 hashed JSON envelope under a `schemeStudy` object with a fixed warning string, and shows the envelope size against the 4,096-byte Solana transaction v1 limit.

Open it at https://nirholas.github.io/multisig-envelope/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it estimates no multisig overhead. `signatures=4` is text copied into the JSON and is never multiplied by a signature size or added to anything. The byte meter measures the printed JSON, not the numbers inside it. The fixed `warning` field says it plainly: "Sizing model; no proof verification is performed."

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   proofBytes=2048
   publicInputsBytes=320
   signatures=4
   accounts=12
   instructionBytes=180
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`crypto`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `schemeStudy` object, and `warning: "Sizing model; no proof verification is performed."`, a fixed string. Values are copied as typed and are never summed or validated.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `multisig-envelope-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not total up signature or instruction bytes, verify a proof, or collect or check multisig signatures. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/multisig-envelope
cd multisig-envelope
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Multisig Envelope?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records size-model lines as a hashed JSON envelope with a constant warning and shows how it sizes against the Solana transaction v1 and legacy limits.

### Does it estimate multisig signer overhead?

No. There is no arithmetic on your numbers. `signatures`, `accounts` and `instructionBytes` are stored as text under `schemeStudy`. The only size figure shown is the length of the JSON itself, plus the fixed 320-byte allowance used for v1.

### Does it check signatures or proofs?

No. It verifies nothing and holds no keys. The `warning` field in the output states that no proof verification is performed, and nothing in the code could perform it.

### Is the proofBytes line a real zero-knowledge proof size?

It is whatever number you type. The sample values (2048 and 320) are illustrative defaults, not measurements of any proof system, and the tool does not know what a proof is.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs. Lines with no separator are left out of the `schemeStudy` object (they still count toward the content hash), and a repeated key keeps its last value. Keys are free-form: nothing treats `signatures` or `proofBytes` as a number.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/multisig-envelope&type=Date)](https://www.star-history.com/#nirholas/multisig-envelope&Date)

<!-- three.ws:growth -->
## Support the project

If multisig-envelope saves you time, **[star it on GitHub](https://github.com/nirholas/multisig-envelope)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=multisig-envelope%3A%20Wrap%20size-model%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmultisig-envelope) · [Share on Bluesky](https://bsky.app/intent/compose?text=multisig-envelope%3A%20Wrap%20size-model%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fmultisig-envelope) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmultisig-envelope) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmultisig-envelope&t=multisig-envelope%3A%20Wrap%20size-model%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmultisig-envelope&title=multisig-envelope%3A%20Wrap%20size-model%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/multisig-envelope` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/multisig-envelope/issues) or [start a discussion](https://github.com/nirholas/multisig-envelope/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/multisig-envelope)](https://github.com/nirholas/multisig-envelope/graphs/contributors)

<!-- /three.ws:growth -->
