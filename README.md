# Antigravity Plugins

Personal Antigravity plugins synced across machines via GitHub.

## Included Plugins

- **`equity-research`** — Institutional-grade equity research & trading analysis skill (fundamentals, catalysts, bull/base/bear valuation scenarios, risks, technicals, options flow, and insider signals).

## Setup on a New Computer (Windows / macOS / Linux)

1. Clone this repository into your home directory:

   ```bash
   git clone https://github.com/mamama285/antigravity-plugins.git ~/antigravity-plugins
   ```

2. Create `~/.gemini/config/plugins.json` with:

   ```json
   {
     "entries": [
       {
         "path": "~/antigravity-plugins"
       }
     ]
   }
   ```

Antigravity automatically discovers all plugins inside `~/antigravity-plugins`.

## Updating Across Machines

Pull updates on another computer:

```bash
git -C ~/antigravity-plugins pull
```

Push new or updated plugins:

```bash
git -C ~/antigravity-plugins add .
git -C ~/antigravity-plugins commit -m "Add or update plugin"
git -C ~/antigravity-plugins push
```
