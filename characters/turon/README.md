# Turoń (Clapjaw)

![Turoń](preview.jpg)

[Release 1.2.2](https://github.com/hretheum/kinari-unquiet-folk/releases/tag/turon-v1.2.2) · CC BY 4.0 · say TOO-ron, with a soft final “n” as in “canyon”

A carollers’ beast with a snapping jaw, and nobody left inside to snap it. 1.96 m tall with the horns.

## Clips

30 fps. In the GLB the clips have the same names.

| Clip | Frames | Use |
|---|---|---|
| `TURON.idle` | 0–179 | loop |
| `TURON.look` | 0–149 | looks to both sides |
| `TURON.snap` | 0–74 | snaps the jaw |
| `TURON.push` | 0–275 | pushes himself along on the sled with the staff; travels |
| `TURON.walk` | 0–40 | loop of 40 frames; moves 0.72 m along -Y, skip frame 40 when looping |
| `TURON.walk_carry` | 0–46 | loop of 46 frames with a weight on the back; moves 0.60 m |
| `TURON.push_soft`, `TURON.walk_soft`, `TURON.walk_carry_soft` | as above | the staff digs in 33–53 mm: for earth, snow or soft wood |
| `TURON.rom` | 0–329 | range of motion, a test clip |

## Controls (Blender)

`CTL.sled`, `CTL.body`, `CTL.neck` (spread over nine vertebrae), `CTL.head` (custom property `eyes` sets the glow), `CTL.jaw` (0–36°), `CTL.foot.L/R`, `CTL.knee.L/R`, `CTL.staff_tip` (constraint “Follow sled”: 0 stays on the floor, 1 rides along), `CTL.coat`, `CTL.key`.

## Known limits

- Hide the sled in the walk clips: objects parented to `CTL.sled` in Blender, the mesh `TURON_sled` in the GLB.
- Avoid close-ups of the head in `look` 48–84 and `push` 75–96, and of the hip in `walk_carry` 0–4: parts intersect slightly.
- Blend the transition after `look`; the ribbons jump otherwise.
- The glow of the eyes is not animated in the GLB.

## The legend

**From tradition.** Turoń is a horned beast from Polish carolling, not a demon. It went from door to door between Christmas and Lent. [2][3] Someone hid under a sheepskin and worked a head with a snapping jaw. [3] The beast teased the household, dropped as if dead, was revived and began its mischief again. [2][3] A 1926 handbook lists it among the animal shows of Shrovetide. [1]

**Our invention.** Nobody is under the hide. The empty harness, the nail teeth, the nine vertebrae, the charred planks, the sled, the staff through his chest and the name Clapjaw are ours.

1. [Adam Fischer, *Lud polski*, 1926](https://pl.wikisource.org/wiki/Lud_polski/Ca%C5%82o%C5%9B%C4%87) (in Polish)
2. [Benedykt Kafel, interview, dzieje.pl](https://dzieje.pl/dziedzictwo-kulturowe/zwyczaje-kolednicze-w-malopolsce-ciagle-zywe) (in Polish)
3. [Pracownia Etnograficzna, “Pochody z turoniem”](https://czteryporyroku.etnograficzna.pl/wp-content/uploads/2026/01/Karnawal-Pochody-z-turoniem.pdf) (in Polish, PDF)
