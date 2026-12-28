# plugin-db-neon

Neon: a [Mailflare](https://github.com/coworkinc/mailflare) plugin.

List it in Mailflare's `mailflare.config.json`; the build downloads it:

```json
{ "plugins": { "db-neon": "1.0.0" } }
```

To work on it, clone this repository into `extensions/plugin-db-neon` of a Mailflare checkout (a folder with `.git` is never replaced). Tests run from Mailflare's folder with `npm test`.
