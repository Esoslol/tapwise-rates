# TapWise card rates

`catalog.json` is the live list of Singapore credit card reward rules that the TapWise app downloads.
The app reads it from https://raw.githubusercontent.com/Esoslol/tapwise-rates/main/catalog.json (GitHub may cache it for about 5 minutes).

To change a rate: edit `src/core/catalog.ts` in the app repo, bump `CATALOG_VERSION`, run
`npm run export-catalog`, and commit the new `catalog.json` here. Phones only take a valid file with a newer version.
