# Installing Gensou no Artemis: Actress School Mystery Adventure, the English translation (v1.0.1)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Gensou no Artemis (Japan)** (SLPS-02563), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Gensou no Artemis (Japan).bin` | 491,043,504 bytes | `b0026578305428fe8399e73a56bf68929a3fcff9` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Put Gensou no Artemis (English).cue from the zip next to the patched file and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `GensouNoArtemis-EN-v1.0.1.xdelta` | The patch |
| `Gensou no Artemis (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Gensou no Artemis (Japan).bin`
2. XDelta patch = `GensouNoArtemis-EN-v1.0.1.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Gensou no Artemis (English).bin`.

### With the command line

```
xdelta3 -d -s "Gensou no Artemis (Japan).bin" "GensouNoArtemis-EN-v1.0.1.xdelta" "Gensou no Artemis (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Gensou no Artemis (English).bin` | 491,043,504 bytes | `93b7d18bf80af8469a5756e7c1ae40c9b29d7c63` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
