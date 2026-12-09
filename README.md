# Multiple Claude Accounts for Mac

> ## ⚠️ Not my original work: credit to Mitch Asser
> This is a **modified copy (derivative work)** of
> [**mitchos-a/multi-claude-accounts**](https://github.com/mitchos-a/multi-claude-accounts) by **Mitch Asser**,
> used under the MIT License. He created the app and all the hard work (running a second, independent Claude Desktop
> as its own Mac app). I only made the small changes listed below. Original copyright notice: see [LICENSE](LICENSE).
> Please star and support his original repo.

Run several Claude Desktop accounts side by side on one Mac. Each account is its own app, with its own sign-in,
its own Dock icon, and the Claude logo in its own color. Your original Claude is never modified.

![The app window with the original Claude and a second account running](screenshot.jpg)

Unofficial and independent. Not affiliated with, endorsed by, or supported by Anthropic. "Claude" is a trademark
of Anthropic. It contains none of Anthropic's code: it starts the Claude Desktop app you already installed, once per
account. It gives no extra usage, and whether several accounts are allowed is between you and Anthropic's terms.
It relies on how Claude Desktop is put together today, so a Claude update can break it until the source is adjusted.

## What changed from the original
- `build.sh` falls back to full Xcode when the Command Line Tools are broken, and strips iCloud/Finder file
  attributes so `codesign` works from a synced folder.
- This README (credit up top, short setup). The app code is otherwise unchanged.

## Build and install
Needs macOS 13+, Claude Desktop at `/Applications/Claude.app`, and Xcode or the Command Line Tools.

```bash
git clone https://github.com/expertazi/multiple-claude-accounts-for-mac.git
cd multiple-claude-accounts-for-mac
./build.sh install
open "/Applications/Claude Accounts.app"
```

Click **New Account**, pick a name and a color, and **Open** it. Sign in to the second account from a private
browser window, or your browser signs you in as the account it already knows.

Tick **Open each account's links in its own browser** to give each account its own browser or Chrome profile
(account "…" then **Edit…** then **Open links in**). Untick it before removing the app.

Check an install (read-only): `"/Applications/Claude Accounts.app/Contents/MacOS/ClaudeAccounts" --doctor`

## Where things go
- Controller: `/Applications/Claude Accounts.app`
- Account apps: `~/Applications/Claude Accounts/Claude <Name>.app`
- Account data: `~/Library/Application Support/Claude Accounts/`

To remove: untick the browser option, quit each account and Claude Accounts, trash those three places, then open
the original Claude once so it takes `claude://` links back.

How it works and what to re-check after a Claude update: [how-it-works.md](how-it-works.md).

## Limits
Colors change the icon, not the window. All accounts share `~/.claude` (Claude Code settings). Link routing needs
the controller running. Not tested on Intel Macs; macOS only.

## License
MIT. Copyright Mitch Asser (original) and Expert Azi (modifications). See [LICENSE](LICENSE).
