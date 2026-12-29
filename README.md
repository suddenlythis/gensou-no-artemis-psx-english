# Gensou no Artemis (PS1) English translation v1.0.1

An unofficial fan translation patch for **Gensou no Artemis: Actress School Mystery Adventure** (Gensou no Artemis / 幻想のアルテミス).
It contains only the changes to the game's files, not the game. You need your own copy of
**Gensou no Artemis (Japan)** (SLPS-02563), the Redump version.

Gensou no Artemis is a detective adventure game from Astrovision, published by Shoeisha in Japan in 2000 for the PlayStation. A young detective goes undercover at a girls' talent school to find out why a star student died. The story is told in voiced scenes with a first-person narrator, and it branches into five routes, one for each of the five girls. This release has the full game in English.

Kyoichi Kusakabe is a university student who has just inherited his late father's seedy little detective office and cannot decide whether to close it. Then Eriko Ikoma, chairwoman of the Ikoma Actress School, walks in with her chatty young relative Ryoko. Kaoru Takahara, a star second-year student at the school, fell from the roof of a school building. The police call it suicide, there was no note, and the school is in an uproar. Kyoichi is to find out why. He moves into the girls' dorm as a temporary instructor, with Ryoko as his self-appointed assistant, and starts asking questions.

**[Download the patch (v1.0.1)](https://github.com/suddenlythis/gensou-no-artemis-psx-english/releases/tag/v1.0.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English menu and the credit">
</p>

## Progress

Version 1.0.1: the whole game in English, from the prologue and the five routes to the menus, the pictures with text and the staff roll.

| Area | Status | Details |
|---|---|---|
| English text system | Done | Every line of dialogue in the game is a picture. The English lines were drawn as new pictures in the game's own format, with a new font |
| Story | Done | The prologue, the common first day, the five routes of Mikoto, Sarasa, Kozue, Moe and Ryoko, their endings and the hints after a bad end |
| Questioning and evidence | Done | The questioning screens, the evening notes, the evidence reviews and the finale deductions |
| Menus and system text | Done | The title menu, the command menus, options, save and load and the memory card messages |
| Pictures with text | Done | Names, places, days, verbs, items, choices and topics, the business card, the threatening note and the script cover |
| Staff roll | Done | The credits after the ending |
| Tested on | DuckStation | |

## About the game

| | |
|---|---|
| Released | 27 January 2000, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Shoeisha |
| Developer | Astrovision |
| Platform | PS1 |
| Product code | SLPS-02563 |

It was never released outside Japan.

Kyoichi Kusakabe is a university student who has just inherited his late father's seedy little detective office and cannot decide whether to close it. Then Eriko Ikoma, chairwoman of the Ikoma Actress School, walks in with her chatty young relative Ryoko. Kaoru Takahara, a star second-year student at the school, fell from the roof of a school building. The police call it suicide, there was no note, and the school is in an uproar. Kyoichi is to find out why. He moves into the girls' dorm as a temporary instructor, with Ryoko as his self-appointed assistant, and starts asking questions.

## Screenshots

| | |
|---|---|
| ![New game: skip the prologue or start from it](screenshots/02_new_game.png) | ![The first line of the prologue, the newspaper report](screenshots/03_first_scene.png) |
| ![Eriko Ikoma, chairwoman of the Ikoma Actress School, in the detective office](screenshots/04_eriko.png) | ![Ryoko Ikoma, Kyoichi's self-appointed assistant](screenshots/05_ryoko.png) |
| ![Kyoichi's narration in front of the girls' dorm](screenshots/06_narration.png) | ![The dorm map, with every place label in English](screenshots/07_dorm_map.png) |
| ![One of Kyoichi's wry thoughts, with Ryoko in a deerstalker](screenshots/08_kyoichi_thought.png) | ![The verb menu: Look or Talk](screenshots/09_verb_menu.png) |
| ![The options screen](screenshots/10_options.png) | ![Choosing a topic to ask about](screenshots/11_topic.png) |

## How to patch

Short version: patch your `Gensou no Artemis (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Put Gensou no Artemis (English).cue from the zip next to the patched file and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- Kyoichi narrates in a wry, mock hard-boiled voice, and the English keeps it. The mystery itself is played straight, so the deductions are clear and in order.
- Names are given name first, such as Kyoichi Kusakabe and Ryoko Ikoma. The readings follow the voice acting and the official furigana.
- There are no Japanese honorifics. The girls who are on first-name terms say Kyoichi, the others say Mr. Kusakabe.
- The reporter Mitarai's name can be misread as the Japanese word for toilet, and Kyoichi does so once. The joke is kept as Mr. Toilet.

## What is in English

- Every line of dialogue and narration, 8,428 pictures of text in 315 files.
- The prologue, the common first day and the five routes of Mikoto, Sarasa, Kozue, Moe and Ryoko, with their endings.
- The questioning screens, the evening notes, the evidence reviews, the finale deductions and the hints after a bad end.
- All choices and question topics.
- Names, places, days, verbs, items, the command menus, the title menu, options and the memory card messages.
- The reporter's business card, the threatening note and the script cover.
- The staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Every line of text in the game is a picture. The patch replaces each Japanese picture with an English one in the same format, at the same place on the disc.
- The English lines are drawn in a new font, with up to four rows in the text window as before.
- The pictures with text listed above were redrawn in English in the style of the original.
- The title screen has the English credit in its bottom right corner. The game has no copyright line on the title screen, so the credit is drawn in the style of the title menu.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- The title logo, which already carries its English subtitle, and the publisher's logo.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.1 | 2026-12-29 | Fixes the game freezing at the first line of text in Beetle PSX HW in RetroArch, both after skipping the prologue and when starting from it. v1.0 works fine in other emulators such as DuckStation but was not working in Beetle PSX HW. The title screen credit now reads v1.0.1. |
| v1.0 | 2026-12-24 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Gensou no Artemis and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
