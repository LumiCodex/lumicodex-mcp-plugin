---
name: lumicodex-album-upload
description: Create or find LumiCodex albums with the LumiCodex MCP server and upload local photos and videos through lumicodex-upload. Use when a user asks to put local photos or videos into a LumiCodex album/container.
---

# LumiCodex Album Upload

Use this workflow when the user wants to create, find, update, publish, or upload media to a LumiCodex album.

## Required Inputs

- A local file or folder path containing photos or videos.
- The target album name or container id.
- A LumiCodex account id only when the account cannot be inferred from the configured API key or uploader configuration.

## Workflow

1. Verify the uploader is available:

   ```bash
   lumicodex-upload --help
   ```

   If it is not on `PATH`, try `$HOME/.lumicodex/bin/lumicodex-upload`.

2. Verify the account and use the uploader's JSON output to list or create the
   target album:

   ```bash
   lumicodex-upload whoami --account ACCOUNT_ID
   lumicodex-upload albums list --account ACCOUNT_ID
   lumicodex-upload albums create --account ACCOUNT_ID \
     --name "ALBUM_NAME" --access private
   ```

   Omit `--account` when the configured key resolves the account unambiguously.
   Choose `public` only when the user asks for a public album. The configured
   `lumicodex-photos` MCP server remains useful for container operations beyond these
   commands.

3. Capture the returned container id exactly. Do not substitute the album name
   for the id.

4. Upload media with the returned container id:

   ```bash
   lumicodex-upload --container CONTAINER_ID --recursive MEDIA_PATH
   ```

   Set `--account ACCOUNT_ID` if needed to target the verified account.
   Check skipped files and processing results. Video requires an enabled
   account and uses resumable Bunny uploads (MP4, MOV, M4V or WebM up to
   5 GB). Allow longer for processing and check original retention before
   promising downloads.

## Operating Rules

- Never print, log, or paste the LumiCodex API key.
- Prefer the production API URL `https://api.lumicodex.com/` unless the user explicitly gives another URL.
- Use `--recursive` for folders unless the user asks to upload only the top level.
- Add `--publish` only for requested publication. Preserve the chosen album access.
- If `lumicodex-upload` reports that no API key is available, tell the user to run the plugin installer or `lumicodex-upload configure`.

## Lightroom Ultra Encoding

Use `encode ultra` only for color-managed, 16-bit Lightroom renders:

```bash
lumicodex-upload encode ultra --codec avif --out ENCODED_DIR INPUT.tif
lumicodex-upload encode ultra --codec jxl --out ENCODED_DIR INPUT.tif
```

Ultra conversion requires libvips with `icc_transform`; AVIF additionally needs
AVIF support. JPEG XL requires `cjxl` with `--override_bitdepth` support. Tools
resolve from `--vips` / `--cjxl`, `LUMICODEX_VIPS_PATH` /
`LUMICODEX_CJXL_PATH`, or `PATH`. Keep the API key in the environment and do not
add network behavior to Lightroom Lua code.
