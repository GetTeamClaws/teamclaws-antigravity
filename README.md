# TeamClaws for Antigravity

Connect Google Antigravity to your TeamClaws cloud workspaces using the official `teamclaws` CLI.

## Prerequisites

1. **Node.js 22 or newer** (`node --version`)
2. **Official TeamClaws CLI**:

   ```sh
   npm install -g teamclaws@latest
   teamclaws --version
   ```

3. **TeamClaws account**: Sign in with `teamclaws login <email>` (browser approval) or sign up at [teamclaws.com](https://teamclaws.com).

## What is included

### Skills

- **teamclaws-onboard** — Guided sign-in, workspace discovery, and project setup.
- **teamclaws-login** — Sign in via browser OAuth 2.0 Device Authorization, check status, or log out safely.
- **teamclaws-pair** — Check device pairing status or pair this computer with a selected workspace.
- **teamclaws-project** — Transfer files, register/rename/hide/delete saved projects, and run jobs or services on a workspace.
- **teamclaws-chat** — Read workspace chat history or start, continue, and resume external-agent TCChat sessions.
- **teamclaws-file-link** — Generate authenticated browser viewer links for workspace files.

### Rules

- Enforces credential boundaries (never expose device credentials, DPoP keys, device codes, or transfer Antigravity/Google OAuth tokens).
- Requires explicit user confirmation before high-impact workspace actions.
- Enforces Google Workspace AI Tools boundaries (use Google Workspace MCP servers or the Google Workspace CLI for Workspace data rather than bypassing them).

## Setup after installing the plugin

1. Ask Antigravity: *"List my TeamClaws workspaces and check pairing status"* (or run `teamclaws auth status`).
2. If signed out, provide your TeamClaws email when asked and approve sign-in in the browser.
3. Select a workspace to pair or run work on. Pairing requires explicit workspace selection and browser approval when requested by the host.

## License

Licensed under the [PolyForm Shield License 1.0.0](LICENSE).
