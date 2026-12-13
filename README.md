# ReWeave public site

GitHub Pages publishes the preview and the user documentation from `docs/`.

Store listing URLs:

- Website: https://himon7.github.io/ReWeave-Docs/
- Privacy policy: https://himon7.github.io/ReWeave-Docs/privacy-policy.html
- Data disclosure: https://himon7.github.io/ReWeave-Docs/data-disclosure.html
- Support: https://himon7.github.io/ReWeave-Docs/support.html
- License terms: https://himon7.github.io/ReWeave-Docs/license.html

Regenerate the guide pages from the app manuals with:

```
npm install marked
node tools/build-docs.js "<app>\docs\user" docs
```

## Release notes

The source is the ReWeave app repository. Edit its versioned JSON under `release-notes/` and follow `docs/STORE_RELEASE_WORKFLOW.md`. From the app root run `python scripts/release_notes.py sync X.Y.Z --site ../ReWeave-Docs` and then `python scripts/release_notes.py check --site ../ReWeave-Docs`. The generated `docs/release-notes.html` keeps earlier versions and permanent anchors. Keep the homepage and documentation index links in place. After publishing the reviewed Pages changes, use `python scripts/release_notes.py check --live` from the app root.
