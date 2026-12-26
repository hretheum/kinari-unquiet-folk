# Południca (Lady Noon)

![Południca](preview.jpg)

[Release 1.0.2](https://github.com/hretheum/kinari-unquiet-folk/releases/tag/poludnica-v1.0.2) · CC BY 4.0 · say poh-wood-NEE-tsa

The noon spirit of the fields, the only one in the band who works in full sun. 2.54 m tall with the ears of grain.

## Clips

30 fps. In the GLB the clips have the same names.

| Clip | Frames | Use |
|---|---|---|
| `POLUDNICA.idle` | 0–149 | loop: stands; skip frame 149 when looping |
| `POLUDNICA.mow` | 0–40 | loop: spins on the spot with the dress open; skip frame 40 when looping |
| `POLUDNICA.noon` | 0–335 | the face drops, the ears open, she spins; from frame 239 she slides 3.69 m along -Y |
| `POLUDNICA.rom` | 0–369 | range of motion, a test clip |

## Controls (Blender)

`CTL.turn` (rotate Z: everything above the base turns), `CTL.skirt` (rotate X, 0–82°: opens the slats and swings the scythes out), `CTL.body`, `CTL.head` (`face` 0–1 drops the mask, `dial` 0–1 opens the ears into a full clock face, `glare` 0–1 is the sun in the mirror), `crown` (rotate Y), `CTL.hand.L/R`, `CTL.elbow.L/R`, `CTL.curl.L/R` (rotate X), `sickle` (child of the left hand). `root` moves the whole character.

She holds the sickle with `CTL.curl.L` at 65–71°; the text inside the `.blend` gives the finger angles.

## Known limits

- Lift the arms before you open the dress.
- `noon` does not run into `mow`: she stops at once and the turn slows, so cut between the two clips. In the GLB her slide is on `root`.
- The glare of the mirror is not animated in the GLB. Set it in the engine as emission of the material `POLUDNICA_mirror`: colour (1.0, 0.80, 0.42), strength 30 × glare². `noon` reaches 30, `mow` holds 2.7.
- Avoid close-ups of the wrists in `rom`: parts intersect by up to 1.2 mm.

## The legend

**From tradition.** The noon spirit of the fields, known to Poles, Czechs, Slovaks and Sorbs. [2] In Lesser Poland she was a tall, very ugly woman in white, with seven black dogs. [1][2] She sat in the grain and the peas from noon to one o’clock and chased children who strayed there. [1] Around Dobrzyń people said that such spirits cut off the heads of those who wandered about at noon instead of going home to eat. [1] She was seen in the whirlwinds of dry summer days and blamed for sunstroke. [1] In a short story by Maria Rodziewiczówna she wears ears of grain on her head and carries a sickle, “not for grain but for human necks”. [3]

**Our invention.** She is a sundial: twelve ears for the hours, and a slow turn with her shadow. The face that opens like a lid, the mirror behind it, the dress of wooden slats, the scythes under it and the name Lady Noon are ours too.

1. [Adam Fischer, *Lud polski*, 1926](https://pl.wikisource.org/wiki/Lud_polski/Ca%C5%82o%C5%9B%C4%87) (in Polish)
2. [Francisco Molina-Moreno, “Żeńskie duchy przyrodnicze w folklorze polskim i w mitologii klasycznej”, 2016](https://ejournals.eu/en/journal_article_files/full_text/018eced8-8381-71b7-b146-e10cd2701dbf/download) (in Polish, PDF)
3. [Maria Rodziewiczówna, “Południca”, a short story](https://pl.wikisource.org/wiki/Po%C5%82udnica) (in Polish)
