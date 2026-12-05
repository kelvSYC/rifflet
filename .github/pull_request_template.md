## Release notes
<!--
One bullet per change consumers will notice, tagged with its component (the directory name under components/):
- [rifflet-core] `ChunkReader` rejects a chunk whose declared size runs past the end of its parent
- [rifflet-civ3] **Breaking:** `Tile.barbarianTribe` is now a `Tribe?` instead of a `String?`
A change that breaks consumers is marked **Breaking:**, needs the release:minor label (release:major from 1.0),
and needs an Upgrading bullet saying what to change:
### Upgrading
- [rifflet-civ3] Read the tribe's name with `Tile.barbarianTribe?.name`
Nothing for consumers to notice? Replace this section's content with: none (optionally ": reason").
-->

## Release

Add the label `release:minor` (while on 0.x) if this PR:

- removes or changes public API (CI enforces this from the `components/*/api/*.api` dumps)
- moves `kotlin-core` or `okio` (exposed through `api`) across a breaking version, i.e. a major change, or a minor change while it is 0.x, unless its own public API did not change
- breaks source compatibility without changing a dump (e.g. new type parameters on an inline function, which break explicit type arguments)
- changes documented behavior (what is parsed or written, exceptions, defaults)
- raises a consumer floor (Kotlin language/API version, `kotlin-stdlib`, Java release) or drops a target

From 1.0, a breaking API change needs `release:major` and an API addition needs `release:minor`.

Otherwise, no label.
