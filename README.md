# Altspace Campfire rides

Ride catalog and bundles for the Campfire world. The world reads `journeys.json` from this repo on every join
(`https://raw.githubusercontent.com/Ladypoly/AltspaceRides/main/journeys.json`), so rides change without republishing the world.

- **journeys.json**: `current` = the ride everyone gets on join; `journeys` = the list on the picker panel, in this order.
  Each entry: `id`, `title`, `sub`, `when`, `asset` (the `.bee` address), optional `admin: true` (admins only), `hidden: true` (not on the panel), `always: true` (loaded for everybody on join, never swapped out; The Well Fall easter egg).
  An entry without `asset` shows as "coming soon".
- **Bundles**: one release per ride (tag = ride id), the `.bee` from Unity's `SnippetBundles` folder as its file.
  Files are too big for the repo itself (100 MB limit); release files can be up to 2 GB.

## Update a ride
1. Unity: run the ride's builder, then `Campfire/Build/Journeys/Save snippet prefab: <ride>`.
2. Creator SDK > Builder > Snippet bundles > Build (same file name every time).
3. `gh release upload <ride-id> SnippetBundles/<file>.bee --clobber -R Ladypoly/AltspaceRides`
   Same address, so the catalog doesn't change. Players get it on their next join.

## Add a ride
1. Add it to `CampfireJourneySnippet.All` in Unity, save its snippet prefab, build the `.bee`.
2. `gh release create <ride-id> SnippetBundles/<file>.bee --title "<title>" -R Ladypoly/AltspaceRides`
3. Add its entry to `journeys.json`; set `current` to its id to make it the default. Commit + push.
   The catalog is cached about 5 minutes.
