# obsidian-redirect

A tiny web redirector for turning `obsidian://open?...` links into tap-friendly HTTPS links that work better from chat surfaces.

## Why this exists

Many messaging clients handle `https://...` links more reliably than raw `obsidian://` URIs.

This project lets an agent produce links like:

```text
https://parkerdaminer.github.io/obsidian-redirect/?url=<encoded-obsidian-url>
```

When opened, the page redirects to the underlying `obsidian://open?...` URI.

## Agent usage

Agents should use this when they want to send a user a direct link to a note in an Obsidian vault from chat.

### Canonical pattern

1. Build the raw Obsidian URI:

```text
obsidian://open?vault=<VAULT_NAME>&file=<URL_ENCODED_PATH>
```

2. URL-encode that entire URI.

3. Append it to the redirector:

```text
https://parkerdaminer.github.io/obsidian-redirect/?url=<ENCODED_OBSIDIAN_URI>
```

## Example

If the vault is `Nebula` and the note path is:

```text
Areas/TaskFlow - Project Status
```

The raw Obsidian URI is:

```text
obsidian://open?vault=Nebula&file=Areas/TaskFlow%20-%20Project%20Status
```

The redirect link becomes:

```text
https://parkerdaminer.github.io/obsidian-redirect/?url=obsidian%3A%2F%2Fopen%3Fvault%3DNebula%26file%3DAreas%252FTaskFlow%2520-%2520Project%2520Status
```

## Recommended agent behavior

- Prefer the redirect link when sending links in Telegram, Signal, Discord, email, or other chat surfaces.
- Keep the vault name exact.
- Use the note path relative to the vault root.
- Encode spaces and special characters safely.
- If the user has a known vault convention, use that convention consistently.

## Harry's convention

For Harry's Nebula vault, agents should generally:

- use vault name: `Nebula`
- point to files under:
  - `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/Nebula/`
- build the note path relative to the vault root
- wrap the final `obsidian://open?...` URI in this redirector before sharing in chat

## Local development

This repo is a static site. `index.html` performs the redirect.

To test locally, open `index.html` in a browser or serve the directory with any simple static file server.
