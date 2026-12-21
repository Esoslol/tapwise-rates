# TapWise card rates

`catalog.json` is the live list of Singapore credit card reward rules that the TapWise app downloads.
It is served by GitHub Pages at https://esoslol.github.io/tapwise-rates/catalog.json.

To change a rate: edit `src/core/catalog.ts` in the app repo, bump `CATALOG_VERSION`, run
`npm run export-catalog`, and commit the new `catalog.json` here. Phones only take a valid file with a newer version.
