# Bernard Moves

Edit your [Bernard](https://bernardmoves.com) website by asking Claude.

You need a Bernard account with a website on it.

## Install

In Claude Code:

```
/plugin install bernard-moves --marketplace context-is-everything/bernard-moves-plugin
```

The first time you use the plugin, Claude asks you to sign in to Bernard and press **Allow**. That screen lists three permissions: read your sites, edit them in a private draft, and publish.

## Things to ask

- "Change the opening hours on my contact page"
- "Swap the photo at the top of my home page"
- "Write a blog post about our summer workshop"
- "Why can't people find my site on Google?"
- "Show me what is waiting to go live, then publish it"

## What is in it

| Part | What it does |
| - | - |
| `edit-site` skill | Finds the right spot, makes a small change and checks it |
| `check-and-publish` skill | Shows what is waiting, then publishes when you ask |
| `get-found` skill | Checks how search engines see your site and fixes the main problems |
| `bernard-site` connection | Connects Claude to your Bernard sites |

## How changes work

Edits to pages go to a private draft, with a preview link for you to check. The live site does not change until the draft is published. Claude can publish the draft, and the plugin tells it to do so only when you ask.

Some actions do not wait for the draft. They take effect at once. The main ones are:

- Uploading, changing or deleting photos, videos and files in your media library
- Scheduling a social post
- Changing the site's name in Bernard
- Adding or removing a visitor statistics or chat tag

The plugin tells Claude to get your clear yes before it does any of these. Asking for that exact change counts as your yes.

## What it runs, sends and stores

- The plugin contains instructions and one connection. It has no scripts or hooks and installs no packages.
- It connects to `https://mcp.bernardmoves.com/mcp/site`, run by Bernard.
- Your requests to Bernard's tools go there, including the text and pictures you ask Claude to put on your site.
- The connection reaches only the sites your Bernard login can edit. That includes their pages, drafts, photos and videos, visitor figures, and your Bernard plan and invoices.
- It cannot read messages sent through your forms or your customer list, and it cannot change who can log in to a site.
- You sign in on Bernard's own page. The plugin never sees or stores your password. To disconnect, open Bernard, go to **Settings**, then **Workshop keys**, and press **Disconnect**.

See the [privacy policy](https://bernardmoves.com/privacy) and [terms](https://bernardmoves.com/terms).

## Help

Email [hello@bernardmoves.com](mailto:hello@bernardmoves.com).
