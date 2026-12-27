# Gears.Connectors.Dropbox

Use a Dropbox folder, in someone's own space or their team's, as connected storage in Gears.

This is the Dropbox connector for Gears, a self-hosted low-code builder for data-driven applications.
Install it from **Administration › Settings › Connectors** in Gears.

> Early and actively evolving, so it may change. It targets `net10.0`.

## What it adds

- **Storage:** a Dropbox folder, with Dropbox's `list_folder` cursor as its change feed.
- **Folder picker:** choose the folder from a list.

## Credentials

Add one to the project's Vault:

| Credential | Description |
| --- | --- |
| **Dropbox sign-in** | Someone signs in once, with Connect. Needs a Dropbox app (scoped access, Full Dropbox) with Gears' callback as its redirect URI. |

## Pipeline nodes

| Node | Description |
| --- | --- |
| **Dropbox: Share link** | Makes a shared link to a file or folder. |

## Building from source

```bash
dotnet build
dotnet test --project tests/Gears.Connectors.Dropbox.Tests
```

The tests use a fake service. To run them against the real one too, set `GEARS_DROPBOX`; the comments in `tests/` say what
it holds.

It's built on [Gears.Core](https://github.com/TernaryTech-io/Gears.Core), at the version `GearsCoreVersion` sets in
`Directory.Packages.props`. It calls Dropbox's HTTP API directly, with no Dropbox SDK.

## License

[Mozilla Public License 2.0](https://github.com/TernaryTech-io/Gears.Connectors.Dropbox/blob/main/LICENSE). Dependencies keep their own licenses.
