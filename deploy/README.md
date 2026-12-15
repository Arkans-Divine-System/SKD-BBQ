# Client preview build

`deploy/site` is a prebuilt copy of `npm run build` (commit noted below) so Vercel can publish the
preview without fetching the private ArkansDS submodule. Rebuild with `npm run ds:setup && npm run build`
and copy `dist/` here to refresh it. Remove this folder once the site has a real build pipeline.
Built from b92153b on 2026-12-15.
