# Leszy (Tall Timber)

![Leszy](preview.jpg)

[Release 1.0.4](https://github.com/hretheum/kinari-unquiet-folk/releases/tag/leszy-v1.0.4) · CC BY 4.0 · say LEH-shih

A forest spirit of pine boughs, iron and lichen. 1.6 m folded up, up to 4.4 m standing tall. Iron rods slide out of his limbs when he grows. His boots are back to front on purpose.

## Clips

30 fps. In the GLB the clips have the same names.

| Clip | Frames | Use |
|---|---|---|
| `LESZY.idle` | 0–160 | loop: three limbs on the ground, one hand feels the air; skip frame 160 when looping |
| `LESZY.lurk` | 0–150 | loop: folded into a heap of branches, once he looks up; skip frame 150 when looping |
| `LESZY.grow` | 0–119 | from `idle` frame 0 to `walk` frame 0; plays once and runs into the walk without a blend |
| `LESZY.walk` | 0–40 | loop on long legs, 2.0 m along -Y; skip frame 40 when looping |
| `LESZY.wake` | 0–353 | he rises, grows, strides over us, leans down, beckons and strikes; plays once |
| `LESZY.rom` | 0–599 | range of motion, a test clip |

## Controls (Blender)

`CTL.all` moves everything, `CTL.body` the hips and trunk. `CTL.foot` with `CTL.knee`, `CTL.roll` tilts the boot, `CTL.wrist` with `CTL.elbow`. Legs and arms are always IK. `CTL.curl` bends the fingers (`curl`, degrees per joint) and spreads them (`spread`).

Growing: the property `grow` of `CTL.foot` and `CTL.wrist` (0–1.8 m) and `neck` of the `head` bone (0–1.2 m). A leg much longer than the hips are high cannot fold, so raise `CTL.body` with it.

Properties of the `head` bone: `jaw`, `blink.L`, `blink.R`. The bones `brow.L` and `brow.R` move the brows, `breath` on `body` moves the ribs.

The beard is three ropes of eight bones. Its motion is baked into the clips: pose it by hand in a new clip.

## Known limits

- In `walk` the rig stays in place. Move the whole figure by 2.0 m each cycle.
- In the GLB he grows only inside the clips.
- The beard ropes press into each other. In a new clip the fingers can cross.
- The claws drag a little just before they lift off in `wake`.

## The legend

**From tradition.** In Russian tradition the leshy is the master of the forest and drives its animals from one wood to another. He can grow taller than the trees or shrink lower than the grass. He wears his left bast shoe on his right foot and his right shoe on his left. He makes a traveller lose the way, then laughs and claps his hands. [1] In Ukrainian stories the lisovyk can appear as a tree. He can mislead a traveller or send game towards a hunter. [2]

**Our invention.** The boots turned back to front, the sliding iron rods, the weights on his beard and the name Tall Timber are ours.

1. [The Russian People, Belief and Customs, “Леший”](https://azbyka.ru/otechnik/Istorija_Tserkvi/russkij-narod-vera-i-obychai-rabota-i-byt-budni-i-prazdniki-tom-1/11) (in Russian)
2. [Internet Encyclopedia of Ukraine, “Lisovyk”](https://www.encyclopediaofukraine.com/display.asp?linkpath=pages%5CL%5CI%5CLisovykIT.htm)
