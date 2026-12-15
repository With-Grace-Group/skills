# With Grace for Claude

This connects Claude, the AI assistant at [claude.ai](https://claude.ai), to
your With Grace account. It is for our clients: landowners we build with and
villa owners.

Once it is on, Claude can find the pages With Grace has shared with you in the
portal, such as progress reports, plans and proposals, read them and answer
your questions about them. You only ever see your own project's pages.

You need a Claude account and the email address With Grace has for you. There
is nothing to download. "MCP" is the name of the technology that links the two.

## How to connect

1. **Add With Grace to Claude.** Open
   [this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=With%20Grace&connectorUrl=https%3A%2F%2Fmcp.wgrace.co%2Fmcp)
   while signed in to Claude, and confirm when it asks. A connector is what Claude calls
   an app it is linked to. Only do this step if With Grace has not been added
   before. If you are not sure, go to step 2 first: if With Grace shows up
   there, you can skip this step.
2. **Turn it on.** Open
   [your connectors](https://claude.ai/new#customize/connectors?q=with+grace),
   find With Grace in the list and switch it on. A With Grace sign in page
   opens. Use the email address With Grace has for you.

Then start a new chat in Claude and ask a question.
[Here are some to try](#try-it).

If your company has a Claude Team or Enterprise plan, the person who manages it
has to do step 1 once for everyone. After that you only need step 2.

If With Grace gave you a read only API key instead, see
[With a read only API key](#with-a-read-only-api-key).

If anything does not work, email [hello@wgrace.co](mailto:hello@wgrace.co) and
we will help you through it.

## What Claude can do for you

- List the pages shared with you on your project.
- Read any of them, summarise it, and answer questions about what it says.
- Compare two of them, for example this month's report with last month's.

Claude only reports what your pages actually say. If something has not been
written down yet, it tells you so rather than guessing. Nothing is changed
without your yes, and a read only API key cannot change anything at all.

## Try it

> What pages has With Grace shared with me?

> Summarise the latest progress report for my project.

> What does the proposal say about the payment schedule?

> What changed between the last two reports?

## Help

Email [hello@wgrace.co](mailto:hello@wgrace.co). Tell us the email address you
signed in with and what you asked Claude, and we will take it from there.

---

# For technical users

Everything below is optional. If the two steps at the top worked, you are done.

Working at With Grace? Your own steps are on the
[Connect page](https://portal.wgrace.co/connect).

## Other ways to connect

### Paste the address yourself

In Claude on the web, Cowork or Desktop: `Settings`, `Connectors`,
`Add custom connector`, and paste:

```
https://mcp.wgrace.co/mcp
```

Then connect, and sign in when prompted.

On a Team or Enterprise plan an owner adds the connector once for the
organisation, after which each person connects their own account.

For Claude Desktop you can edit the config directly:

```json
{
  "mcpServers": {
    "withgrace": {
      "type": "http",
      "url": "https://mcp.wgrace.co/mcp"
    }
  }
}
```

Restart, then approve the sign in when it prompts.

### Coding agents on your machine

For Claude Code, Codex, Gemini CLI and Cursor, which keep their settings in
files rather than in an account.

```bash
npx withgrace auth login
npx withgrace connect
```

The first prints a short code. Open the link it shows, sign in, and approve.
That sign in is the one step nobody can do on your behalf, because it is your
password. The second finds the coding agents installed on your machine and
writes each one's configuration for you.

It needs Node 20 or newer, and it installs nothing permanently.

Check it worked:

```bash
npx withgrace auth status
```

You want every agent listed as connected. To disconnect everything and end the
credential for good:

```bash
npx withgrace auth logout
```

That revokes on the server first, so the credential is dead even if a copy of a
config file survives somewhere.

Verified with Claude Code, Gemini CLI and Codex. Anything else can take the
block to paste from `npx withgrace connect --print`.

### Or set up one agent by hand

Every agent can also be pointed at the connector directly, which is useful if
you would rather not run anything.

**Claude Code**

```bash
claude mcp add --transport http --scope user withgrace https://mcp.wgrace.co/mcp
claude mcp login withgrace
```

Check with `claude mcp list`. You want a connected marker. Needs authentication
means the sign in has not finished.

Over SSH, add `--no-browser` to the login. It prints a URL to open elsewhere and
waits for you to paste back the address you land on. That needs a real terminal,
so it will not work from inside an assistant. `npx withgrace auth login` has no
such limitation, which is why it is the recommended route.

**Codex**

```bash
codex mcp add withgrace --url https://mcp.wgrace.co/mcp
codex mcp login withgrace
```

Check with `codex mcp get withgrace`.

### With a read only API key

A With Grace super admin can make you a read only API key. It does not expire,
and it only reads: your assistant sees what your own sign in shows you, and
nothing it does can change anything. Keep it private, like a password.

**Claude Code**

```bash
claude mcp add --transport http --scope user withgrace https://mcp.wgrace.co/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

**Claude Desktop** needs Node 20 or newer. Add this to
`claude_desktop_config.json`, then restart Claude:

```json
{
  "mcpServers": {
    "withgrace": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.wgrace.co/mcp", "--header", "Authorization:${WG_KEY}"],
      "env": { "WG_KEY": "Bearer YOUR_KEY" }
    }
  }
}
```

**A script** reads the portal's API as you:

```bash
curl -H "Authorization: Bearer YOUR_KEY" https://portal.wgrace.co/api/tokens
```

Claude on the web (claude.ai) cannot take a key. There you add the connector
and sign in, as at the top of this page. To stop a key, revoke it at
[portal.wgrace.co/connect](https://portal.wgrace.co/connect), or ask With Grace
to revoke it.

## Managing access

Open [portal.wgrace.co/connect](https://portal.wgrace.co/connect) and sign in to
see every credential on your account and revoke any of them. Revocation takes
effect on the next request. A With Grace super admin can also revoke one for
you: email [hello@wgrace.co](mailto:hello@wgrace.co).

A client that signs in through the browser gets its own credential, so revoking
it leaves the others alone. A token you create by hand and paste into several
places is one credential in several files, and revoking it disconnects all of
them at once.

### Connecting something that has no browser

A script or a scheduled job cannot sign in interactively. Sign in once on a
machine that can, then reuse the credential, or use a read only API key from
With Grace, and send it as a header:

```
Authorization: Bearer YOUR_TOKEN
```

A token is a credential. It belongs in a config file, not in a shared document,
a screenshot or a repository.

## Troubleshooting

**The assistant says it has no With Grace tools.** The client did not load the
config. Restart it, and check the file is valid JSON or TOML.

**Every call is refused.** The connection was revoked, or the sign in never
finished. Run `npx withgrace auth status` to see which it is, then
`npx withgrace auth login` again.

**`Failed to connect` with an HTTP code.** The client could not reach the
connector at all. Check the URL is exactly `https://mcp.wgrace.co/mcp`.

**`Pending approval`.** The connector was added to a project rather than to
you. Run `claude` and approve it, or add it again with `--scope user`.

**403 when you test the URL with curl.** Almost always your own network, not
ours. An unauthenticated request to the connector answers `401` with a
`WWW-Authenticate` header naming where to sign in. A `403` with no such header
means something between you and us refused the connection, which is common from
inside sandboxed containers.

**Claude says With Grace is not available for your account.** Your account is
not set up for Claude yet. Email [hello@wgrace.co](mailto:hello@wgrace.co) with
the address you signed in with, and we will set it up.

## Support

Email [hello@wgrace.co](mailto:hello@wgrace.co).
