# Stainless

Open the links of a note in the Stainless browser.

This is an optional [Denote](https://github.com/denote-io/denote) plugin. It is
being built: this version only sets up the package. The plan for the first
implementation pass is in the open pull request.

## Development

Use the Node.js version in `.node-version`.

```bash
npm ci
npm run typecheck
npm test
npm run check     # manifest, guide, and import boundaries
npm run package   # build, verify, and write .plugin-artifacts/denote.stainless-<version>.tgz
```

The build uses the [Denote plugin SDK](https://github.com/denote-io/denote-plugin-sdk)
and its `denote-plugin` command.

## License

[MIT](LICENSE).
