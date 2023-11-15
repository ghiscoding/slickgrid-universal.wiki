# WIP (see [Roadmap 4.0](https://github.com/ghiscoding/slickgrid-universal/discussions/1108))
## Merging SlickGrid into Slickgrid-Universal

This new major release is dropping SlickGrid entirely and is instead moving the SlickGrid core library code directly into Slickgrid-Universal to avoid being dependent on one another. The reason to move core lib into the project is for simplicity but is also allowing us to drop code that we never used in Slickgrid-Universal (i.e. SlickGrid has its own `autosize` which is different than our `ResizerService`, migrating SlickGrid to native JS also required a few utils that also exists and are exactly the same in Slickgrid-Universal, so we end up eliminating a few areas of duplicated code). This new release also improves CSP (Content Security Policy) compliance.

#### Major Changes - Quick Summary
- minimum requirements bump
  - Node 18 is now required
  - TypeScript build is now targeting ES2021 (bumped from ES2018)

---

**NOTE:** if you come from an earlier version, please make sure to follow each migration in their respected order

## Changes
### dist folder
The `dist/commonjs` folder was renamed as `dist/cjs` to make it shorter and follow the other builds (cjs, esm), it is also following the convention used in the industry.
- not sure if it affects any users? Style is in a separate folder, so this rename should be transparent? 
   - Needs verification...

### Deprecated code

##### GraphQL Service
- `isWithCursor` was renamed to `useCursor`

##### Column
- `exportColumnWidth` was removed, please use `excelExportOptions` instead

##### Header Menu
- `items` list was renamed as `commandItems` to align with all other Menu extensions

