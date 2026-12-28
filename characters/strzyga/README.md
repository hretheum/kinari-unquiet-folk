# Strzyga (Twotick)

![Strzyga](preview.jpg)

[Release 2.0.3](https://github.com/hretheum/kinari-unquiet-folk/releases/tag/strzyga-v2.0.3) · CC BY 4.0 · say STSHIH-gah

A figure hewn from wood with two hearts in a hollow in her chest. 1.35 m high in a crouch. She walks on two feet and one fist.

## Clips

30 fps. In the GLB the clips have the same names.

| Clip | Frames | Use |
|---|---|---|
| `STRZYGA.idle` | 0–160 | loop: leaning on the big fist; skip frame 160 when looping |
| `STRZYGA.lurk` | 0–150 | loop: crouched behind her hair, once she looks out; skip frame 150 when looping |
| `STRZYGA.walk` | 0–30 | loop: one cycle, 0.53 m along -Y; skip frame 30 when looping |
| `STRZYGA.wake` | 0–314 | she crouches, snaps her head up, limps on her fist, shakes herself, roars and strikes; plays once |
| `STRZYGA.rom` | 0–519 | range of motion, a test clip |

## Controls (Blender)

`CTL.all` moves everything. `CTL.body` (hips), `spine0`–`spine2`, `neck0`–`neck1`, `head`, `clav`. `CTL.hand` with `CTL.elbow` and `CTL.foot` with `CTL.knee` (property `ik`: 1 = IK, 0 = FK), `CTL.curl` for the fingers, `CTL.roll` lifts the heel, `CTL.toes`.

Properties of the `head` bone: `jaw`, `eyes` (light), `look` (1 = the eyes follow `CTL.look`), `blink`, `snarl`, `brow`, `smile`. The scale of `heart.L` and `heart.R` is the beat; `warm` and `cold` on `spine1` set their light.

The hair (15 locks) and the loincloth (7 flaps) have their own bones. Their motion is baked into the clips: pose them by hand in a new clip.

## Known limits

- In `walk` the rig stays in place. Move the whole figure by 0.53 m each cycle.
- Going from `idle` to `walk` needs a blend.
- The hair and the loincloth can pass through the body. The fist can touch the toes of the left foot.
- The light of the eyes and the hearts is constant in the GLB. `STRZYGA_eyes`, `STRZYGA_heart_warm` and `STRZYGA_heart_cold` are separate materials, so an engine can dim them.

## The legend

**From tradition.** Fischer writes that a strzyga often meant a female upiór or a zmora, a spirit that troubles sleepers. Flame bursts from her mouth and her breath alone can kill. In one belief from Lesser Poland a person has two souls: one must be baptised and the other confirmed. [2] A second row of teeth could mark someone who would return from the dead. A Polish account published in 1894 tells of people with two hearts. When one dies, the other comes to life, and the dead person makes trouble at night. [1]

**Our invention.** The great feet, the fist she walks on, the warm and the cold heart in the hollow of her chest and the name Twotick are ours.

1. [Słownik polskiej bajki ludowej, “Strzygoń/strzyga”](https://bajka.umk.pl/slownik/lista-hasel/haslo/?id=168) (in Polish)
2. [Adam Fischer, *Lud polski*, 1926](https://pl.wikisource.org/wiki/Lud_polski/Ca%C5%82o%C5%9B%C4%87) (in Polish)
