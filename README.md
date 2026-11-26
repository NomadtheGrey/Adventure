# Adventure — ARCHIVE, as found

**Status: archived exactly as recovered. Not converted to a modern Unity.**

## Provenance

Recovered from Adam Bailey's Box account (`Unity Projects/Adventure`) on
2026-11-26 and uploaded file-for-file. Every file's SHA was verified against
the downloaded copy after the push. The first commit in this repo is the
project exactly as it sat in Box; this README arrived in a later commit and
is one of only two files here that aren't original (the other is
`.gitignore`).

## Dating

Unity 4.x era, by the project's own evidence: UnityScript (`.js`) files —
discontinued in 2018 — Visual Studio 2008-format solution files, and no
`ProjectVersion.txt`, which this era of Unity didn't write.

## What it is

The first step of the Adventure line, and only the first step: a single
scene, `AdventureMap1`, built around one imported map model
(`Adventure.fbx`) and its materials, on top of Unity's Standard Assets.
There is no code of its own in here at all — no player, no mechanics.
The game arrived in its sibling, `Adventure2`; this repo is the map
before the game, kept because first steps are the point of an archive.

208 files, ~48 MB (mostly Standard Assets and model data).

## What was left behind

Regenerable bulk was not archived: `Library/`. The `.csproj` and `.sln`
files ARE committed, deliberately — they're part of the as-found state.

## Conversion

Not attempted. Opening this in a modern Unity would auto-upgrade the
project format, but any UnityScript would need rewriting in C# by hand.
That is a separate project, for another day.
