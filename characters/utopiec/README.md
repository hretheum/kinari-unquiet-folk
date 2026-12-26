# Utopiec (Bilge)

![Utopiec](preview.jpg)

[Release 1.0.2](https://github.com/hretheum/kinari-unquiet-folk/releases/tag/utopiec-v1.0.2) · CC BY 4.0 · say oo-TOP-yets

A drowned man who lives under an upturned boat and carries it like a shell. 2.5 m long, about 1.2 m high on all fours.

## Clips

30 fps. In the GLB the clips have the same names.

| Clip | Frames | Use |
|---|---|---|
| `UTOPIEC.idle` | 0–150 | loop: the hull is closed, an old boat on the shore, one knock from inside; skip frame 150 when looping |
| `UTOPIEC.wait` | 0–120 | loop: on all fours, listening; skip frame 120 when looping |
| `UTOPIEC.crawl` | 0–32 | loop: two strides, 0.96 m along -Y; skip frame 32 when looping |
| `UTOPIEC.wake` | 0–335 | the boat opens, he stands up, crawls and strikes; plays once |
| `UTOPIEC.rom` | 0–479 | range of motion, a test clip |

## Controls (Blender)

`CTL.all` (everything but the chain), `CTL.body` (`souls` sets the light in the cups), `CTL.hip`, `CTL.neck` (spread over five vertebrae), `CTL.head` (`jaw`, `eyes`, `throat`), `CTL.boat` (rotate X opens the bow), `CTL.hand` and `CTL.foot` with `CTL.elbow` and `CTL.knee`, `CTL.curl` and `CTL.toes`. Hair, waterweed and cups have their own bones; `link00`–`link19` and `anchor` are free in world space.

`throat` lights a small bead deep inside the head. It cannot be seen from the front.

## Known limits

- In `crawl` the root stays in place. Move the whole figure by 0.96 m each cycle, anchor included.
- `CTL.all` does not move the last link and the anchor.
- The knees reach the edge of the boat first. Raise `CTL.boat` by 5–14 cm before the body rolls more than 3°, sinks more than 4 cm or a foot lifts more than 8 cm.
- For close-ups check the waterweed against the chain in `idle` and the hair against a finger in `wake` 92–93 and 114: parts intersect by up to 4.3 mm.
- The light of the eyes and the souls is constant in the GLB, so in `idle` the eyes glow there, while in Blender they go dark.

## The legend

**From tradition.** A Polish water spirit. In folk stories people who drowned turn into one. [1] He is often as small as a child, with a big head and long, thin arms and legs. [1][2] He takes at least one bather from the river every year. [2] In tales from Cieszyn Silesia he is a small man, dripping with water, with a very large head and staring green eyes. After Saint John’s Day he loses his evil power but still haunts the river. [3] In his house under the water he keeps the souls of the drowned in clay pots. In one tale a girl uncovers them and lets the souls go. [1][3] The Czech vodník does much the same: he keeps souls in pots or little cups. [4]

**Our invention.** The boat he lives under and wears like a shell, the anchor on its chain, the soul cups hung under the ribs of the hull and the name Bilge are ours.

1. [Słownik polskiej bajki ludowej, “Topielec”](https://bajka.umk.pl/slownik/lista-hasel/haslo/?id=179) (in Polish)
2. [Adam Fischer, *Lud polski*, 1926](https://pl.wikisource.org/wiki/Lud_polski/Ca%C5%82o%C5%9B%C4%87) (in Polish)
3. [Visit Cieszyn, “About drowners”](https://visitcieszyn.com/en/about-drowners) (in English)
4. [Czech Wikipedia, “Vodník”](https://cs.wikipedia.org/wiki/Vodn%C3%ADk) (in Czech)
