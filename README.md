# Semantic model metadata check

A single static page. No server, no build step, nothing is uploaded: the check runs in the visitor's browser.

Accepts a Power BI Project (`.pbip`) folder, its `.SemanticModel` folder (TMDL), a `model.bim` file, or `.tmdl` files.
A `.pbix` cannot be read in a browser; the page explains how to save it as a `.pbip` project first.

## What it checks
Twenty fixed rules grade the model Poor, Middle or Good, and say what to do next (draft, ask the owner, nothing, or blocked).
- **Standard check** (any model that is not Certified or Master data): table, measure and column descriptions, an active owner, a sensitivity label.
- **Strict check** (Certified or Master data): all twenty rules, adding relationships, keys, grain, measure quality, naming, security roles and synonyms.

Endorsement, owner and sensitivity label are not stored in the model files, so the page asks for them. Anything left blank is shown as "could not be checked", never as passed.

## Publish with GitHub Pages
1. Create a repository and upload `index.html` and `.nojekyll` to the main branch.
2. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
3. After a minute the page is live at `https://<owner>.github.io/<repo>/`.

## Change the rules
Everything is in the first script block of `index.html`:
- `DEFAULT_CFG` holds the limits (60% and 90%), the minimum description lengths and the list of self-explanatory columns.
- `RULE_FUNCS` holds one function per rule (D1 to A1). To add a rule, add a function and put its id in `RULE_ORDER`.
- `assess` does the routing, scoring and next step.
- `parseTmdl` and `loadModels` read the `.pbip` files.
