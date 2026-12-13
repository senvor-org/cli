# senvor CLI

The `senvor` command line for [senvor](https://www.usesenvor.com): sign in, send email, call any API tool, and run a local MCP server so AI apps on your machine can use senvor.

## Install

```sh
curl -fsSL https://app.usesenvor.com/install.sh | sh
```

Or with Go:

```sh
go install github.com/senvor-org/cli/cmd/senvor@latest
```

Prebuilt archives and `.deb`, `.rpm` and `.apk` packages for macOS, Linux, Windows and FreeBSD are on the [releases page](https://github.com/senvor-org/cli/releases), with checksums and build attestations.

## Use

```sh
senvor login
senvor send --to ada@example.com --from "Acme <hi@acme.com>" --subject Hi --text "Hello"
senvor tools
senvor mcp
```

`senvor --help` lists every command. Set `SENVOR_API_KEY` to use an API key instead of signing in, for CI and servers, and `SENVOR_URL` (or `--url`) to point at another server. Risky actions ask you to confirm in the terminal first.

## Develop

```sh
go build ./cmd/senvor
go test ./...
```

Releases are built by GoReleaser from `v*` tags. Write the release notes in `cmd/senvor/CHANGELOG.md` before tagging.

## License

MIT. The senvor service itself is not open source.
