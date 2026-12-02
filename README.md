# PHZ Player Guide

The source of the player guide for our Project Zomboid server, published with GitHub Pages at <https://noopectro.github.io/PHZomboid-Docs/>.

It uses the [Just the Docs](https://just-the-docs.com/) theme. GitHub builds the site itself on every push to `main`: there is nothing to install or run.

## Editing

- Each page is a Markdown file. `index.md` is the home page; the guides for our own mods are in `mods/`.
- A new mod page goes in `mods/` with this at the top, where `nav_order` sets its place in the sidebar:

  ```yaml
  ---
  title: Page title
  parent: Our mods
  nav_order: 5
  ---
  ```

## What never goes on this site

The site is public. Never add the server's address, port or password, or Workshop item numbers or links. Players get those from the admins.
