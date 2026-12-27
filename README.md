# Steak Networks Launcher

A single-page launcher that discovers HTML games from:

- [steaksource](https://github.com/Hacker12341912/steaksource)
- [Offline-HTML-Games-Pack](https://github.com/Hacker12341912/Offline-HTML-Games-Pack)

The launcher excludes launcher/tool pages, searches games by name, and removes duplicate filenames across the collections. Game tiles use generated Seahawks-colored artwork because the source repositories do not contain standalone thumbnail images.

## Change where games are hosted

Edit `GAME_HOSTS` near the beginning of the script in `index.html`:

```js
const GAME_HOSTS = {
  steaksource: "https://cdn.jsdelivr.net/gh/Hacker12341912/steaksource@main/",
  offlinePack: "https://cdn.jsdelivr.net/gh/Hacker12341912/Offline-HTML-Games-Pack@master/"
};
```

Replace either value with that repository's GitHub Pages root or another static-host root. Keep the trailing slash. The list of game files is discovered through the GitHub API; game HTML is opened from the configured host.

## Publish

Enable GitHub Pages for this repository from its `main` branch and `/ (root)`. Open the published `index.html` to use the launcher.
