# Husks Drop Sand (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Husks Drop Sand in the game](./docs/cover.webp)

![drops](./docs/drops.webp)
<!-- /pictures -->

Husks drop sand when they die, more with Looting. For Minecraft `26.4.1` with
[Marrow](https://marrowmc.com), written in Blood. Server side: in multiplayer only the server needs
it.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Mars-The-Planet/Husks-Drop-Sand](https://github.com/Mars-The-Planet/Husks-Drop-Sand) (commit
> `5b3d4f63c357c83cee3e1b8c8f5d6f48b54475f5`). It is not made by, endorsed by, or affiliated with
> the upstream author or Mojang Studios. It was written new in Blood after the behaviour of the
> upstream mod.

## Options

On the settings screen of the mod list in singleplayer. On a dedicated server they are in
`config/husksdropsand.bcfg`, and `/marrow config reload` applies a change to the file.

| Option | Default | Meaning |
|---|---|---|
| `min_rolls` | 0 | Least sand from one husk, before Looting |
| `max_rolls` | 1 | Most sand from one husk, before Looting |

Each Looting level adds up to one more sand, the way Looting works on Minecraft's own mob drops.
While the game rule for mob drops is off, husks drop nothing. A maximum below the minimum gives the
minimum.

## Better than the original

A change of the options works on the next husk. The original needs a restart.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add husksdropsand`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/husksdropsand.json`](./tests/e2e/husksdropsand.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream mod: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
