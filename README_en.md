# PluginResource

[中文](README.md)

Resource hosting for Loon plugins, backing https://hub.omnpc.com.

## What this is

This repository hosts the runtime resources that Loon plugin (`.lpx`) files
reference: JavaScript and jq scripts, plugin icons, and zip payloads.
Plugin files point at these resources via `raw.githubusercontent.com` URLs,
so the plugins work without depending on third-party hosting.

## Layout

- `Resource/JavaScript/` — JavaScript files referenced by plugin scripts,
  organized by plugin name.
- `Resource/JQLang/` — jq scripts for JSON rewriting.
- `Resource/icons/` — Plugin icons (120px PNG), one per plugin,
  named `<PluginName>.png`.
- `Resource/Zip/` — Zip payloads referenced by plugins.

## URL pattern

Resources are fetched at runtime via:

```
https://raw.githubusercontent.com/xuxuliooo/PluginResource/main/Resource/<path>
```

For example, a script at `Resource/JavaScript/Example/Example_remove_ads.js`
is referenced as
`https://raw.githubusercontent.com/xuxuliooo/PluginResource/main/Resource/JavaScript/Example/Example_remove_ads.js`.

## Notes

- Plugin definitions (`.lpx`) live on hub.omnpc.com, not in this repository.
- This repository hosts only the resources those plugins fetch at runtime.
