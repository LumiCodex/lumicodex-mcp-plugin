# LumiCodex MCP Plugin

Connect Codex or Claude Code to the LumiCodex tools you need. Each server
has its own browser login and OAuth resource under `https://api.lumicodex.com`.

| Server | Path | Use it for |
| --- | --- | --- |
| `lumicodex-photos` | `/mcp/photos` | Albums, collections, client galleries, feeds and photo details |
| `lumicodex-websites` | `/mcp/websites` | Portfolio drafts, previews, publishing, domains, access and enquiries |
| `lumicodex-commerce` | `/mcp/commerce` | One-time gallery sales, prices, rights and order history |
| `lumicodex-documents` | `/mcp/documents` | Document processing and saved photo PDFs |
| `lumicodex-signatures` | `/mcp/signatures` | Envelopes, library contracts, signature requests and delivery receipts |

Both clients register all five servers. Enable just the ones you need.
Use `Echo` to test a connection and `accounts_list` to choose the account.
Prepaid ConsentFlow stays separate at `/mcp/consentflow/{accountId}` and
requires its own workspace key.

Use `lumicodex-upload` to move photos into albums, upload temporary documents
and save finished files locally.

The standalone uploader source is included under `src/LumiCodex.Upload` so this
plugin repository can build release assets after it is published.

## What Users Need

- A LumiCodex account for MCP browser authentication.
- An account id and API key only when installing the local uploader.
- `curl`, `tar`, and `unzip` on macOS/Linux, or PowerShell on Windows.
- Linux only: `secret-tool` from libsecret if you want the uploader to store
  the API key in the OS credential store.

## Install The Uploader

After this repository is public and has release assets, users can install the
best native uploader for their platform:

```bash
./scripts/install-uploader.sh --repo OWNER/REPO --account ACCOUNT_ID
```

PowerShell:

```powershell
.\scripts\install-uploader.ps1 -Repo OWNER/REPO -Account ACCOUNT_ID
```

The installer downloads a native AOT asset when one exists. If no native asset
matches the platform, it falls back to the universal .NET 10 asset and requires
`dotnet` on `PATH`.

Set `LUMICODEX_API_KEY` before running the installer to avoid an interactive
prompt:

```bash
LUMICODEX_API_KEY=... ./scripts/install-uploader.sh --repo OWNER/REPO --account ACCOUNT_ID
```

The installer runs:

```bash
lumicodex-upload configure --api-url https://api.lumicodex.com/ --account ACCOUNT_ID
```

That validates the API key and stores it in the OS credential store.

## MCP Authentication

The production HTTP MCP servers use OAuth 2.1 authorization-code flow with PKCE.
No `LUMICODEX_API_KEY` export is required. After installing the plugin,
authorize the scopes you want and approve each connection in the browser.

For Codex, authenticate each scope when you need it:

```bash
codex mcp login lumicodex-photos
```

The Codex entries are marked non-required, so a missing login or LumiCodex
endpoint outage does not abort Codex startup. Claude Code users
can run `/mcp`, select a LumiCodex server, and complete the browser login.

API-key authentication remains supported by the server for automation and the
uploader. To use it for MCP instead of OAuth, add an `x-api-key` header through
the client's private user configuration; do not commit the key to this plugin.

## Local Claude Code Test

From the parent folder:

```bash
claude --plugin-dir ./lumicodex-mcp-plugin
```

Inside Claude Code, run `/mcp` to confirm the scoped servers you kept (for
example `lumicodex-photos`) are connected.

## Upload Workflow

After the plugin and uploader are configured, ask the agent to create or find an
album and upload a local folder. The packaged `lumicodex-album-upload` skill
instructs the agent to:

1. Use the LumiCodex photos MCP server (`lumicodex-photos`) to find or create the album.
2. Capture the returned container id.
3. Run `lumicodex-upload --container CONTAINER_ID --recursive --publish PHOTO_PATH`.

The uploader supports `.jpg`, `.jpeg`, `.jfif`, `.png`, `.webp`, `.jxl`,
`.tif`, `.tiff`, `.jp2`, `.avif`, and `.bmp`.

## Collection Workflow

Use `groups_create` with purpose `collection`, `customer-delivery` for a client
gallery, or `feed`. Link a website with `websiteId` and unlink it with
`groups_update` and `removeWebsite: true`. Read `groups_get_gallery_access`
before replacing invitations or changing a password. Check the client
download settings separately from the rights on a share link.

Read `orderingRevision` with `groups_get` and pass it as `expectedRevision`
to `groups_set_ordering`. Use `DateUpload` for creation date, `FileName` for
album name or `Manual` with the full `containerIds` sequence. After a
conflict, read the current order again. Publish the draft with `groups_publish`
and take the snapshot offline with `groups_unpublish`.

## Hosted feeds

Feeds keep each album's access by default when adding albums or making the
feed public. To specify this explicitly, add albums with
`adoptCollectionAccess: false` and set `albums` to `CollectionOnly` in
`groups_set_access`. Check the public preview, then publish the albums and collection. Read `feeds_get`
and pass its revision to `feeds_save`. Check the post URL and follower count
before asking for permission to send a separate `feeds_announce` email.

## Portfolio websites

Start with `websites_list` and `websites_capabilities`. Read the identity and
brief before editing. Use a fresh request ID for each job and reuse it for
identical retries. Poll `websites_get_job` to completion. Review the draft
with `websites_preview` before confirming publication. Rollback switches
the live deployment. Restore also replaces the draft.

## One-time gallery sales

Check `commerce_status` and let the seller complete setup and accept the
terms in the admin. Read `commerce_get_sale`, then confirm the gallery,
price in cents, currency and download rights before calling
`commerce_save_sale` with the current revision. Saving makes the gallery
private and can close a public feed. Buyers complete checkout themselves.
Use `commerce_list_sales` to find orders. Refunds require platform support.

## Document Workflow

Browse `documents_catalog` and pass a template ID for field requirements.
Create a saved PDF with `documents_make_photo`. Check `documents_get_photo`
before requesting a private link with `documents_download_photo`.

For contracts, use `contracts_catalog`, check the studio profile and show the
sender a `contracts_preview`. Obtain each required declaration from the sender.
Use a personal login for `contracts_create` or `contracts_send_pdf`. Reuse the
same request ID on identical retries. Only the intended signer may open a
countersigning link. Preview gallery deliveries before sending them.

For ordinary envelopes, provide a document, an identifiable sender and a
name and email for each recipient. Sequential delivery invites the first
recipient. Parallel delivery invites everyone. Check the envelope status
before retrying a timed-out send.

For the signatures and documents tools, the `lumicodex-document-transfer` skill
moves document bytes with the uploader instead of base64 through the agent:

1. `lumicodex-upload documents upload contract.pdf` → JSON `{ id, name }` per file.
2. Use each `id` as `Source.documentId` for a documents tool, or fetch a URL via
   `documents_get_download_url` for `envelopes_add_document`.
3. Save a processed result with
   `lumicodex-upload documents download --out ./result.pdf "PRESIGNED_URL"`.

Document downloads use only the presigned URL and need no API key; uploads need
an API key with `Process` permission.

## Build Release Assets

From this plugin repository:

```bash
./scripts/publish-uploader.sh --rid linux-x64
```

The script builds from `./src` by default. Use `--source` only when syncing or
testing against a neighboring backend checkout.

Build only the universal framework-dependent .NET 10 assets:

```bash
./scripts/publish-uploader.sh --only-universal
```

Build only a native AOT asset:

```bash
./scripts/publish-uploader.sh --no-universal --rid linux-x64
```

Native AOT builds must run on the target OS family. The included GitHub Actions
workflow builds release assets for Linux, macOS, and Windows x64/arm64 runners
and attaches them to a GitHub release when a release is published.

## Sync Uploader Source

When `LumiCodex.Upload` changes in the backend solution, refresh the vendored
copy before publishing the plugin repository:

```bash
./scripts/sync-uploader-source.sh ../LumiCodex/LumiCodexSolution/LumiCodex.Upload
```

See `RELEASE.md` for the release checklist and asset list.
