# wildscale-media

Public media files for educational short videos.

## Channel folders

Each bot reads and writes only its own folder:

| Folder | Channel | Owner |
|---|---|---|
| `wildscale/` | Wild Scale Facts | Wild Scale Facts bot |
| `stillink/` | Still Ink Stories | Wild Scale Facts bot |
| `realcheck/` | RealCheck Network | RealCheck Network bot |
| `blunderchesstv/` | Blunder Chess TV | Blunder Chess TV bot |

Do not add, edit, or delete files in another bot's folder. New uploads should go only in the folder the bot owns.

## Legacy paths

Files that already lived at the repository root (and any other pre-split paths, including existing files under `blunderchesstv/`) are kept in place so queued Buffer posts and other raw GitHub URLs keep working. **Do not delete or rename those old paths without TJ's OK.**

## Audio versions (`*_audio.mp4`)

Files ending in `_audio.mp4` carry an original soundtrack synthesized from scratch in Python/numpy
(sine-wave pad, synthesized kick/hi-hat, filtered-noise whoosh, additive-synthesis bell, pitch-swept pop).
No samples, recordings, or third-party music are used. Video streams are bit-identical to the originals.
