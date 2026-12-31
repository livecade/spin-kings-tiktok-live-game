# Spin Kings - Interactive TikTok Live Game

> Your viewers are spinning tops. The last one turning is king.

![Spin Kings](thumbnail.webp)

Every viewer is a heavy metal spinning top with their photo on it. The tops crash in a glowing bowl, sparks fly, the bowl heats up, and the last one spinning wears the crown.

**[Play Spin Kings on Livecade](https://livecade.io/games/spin-kings/?utm_source=github&utm_medium=readme&utm_campaign=spin-kings)** - runs as a single browser source in OBS, Streamlabs, or TikTok LIVE Studio. Nothing for viewers to install.

## How viewers play

Viewers take part with the actions TikTok already gives them: **comments**, **gifts**, **likes**, **follows**. Every action below is rebindable, so you decide which interaction drives which effect.

| Action | What it does |
| --- | --- |
| **In the Bowl** | Throws the viewer's top into the bowl. Any comment by default |
| **Charge** | The top rushes at a rival at once, with a little more spin. Every 15 likes by default |
| **Silver Rim** | Makes the viewer's top silver for the rest of the stream. A follow by default |
| **Cord** | A burning cord pulls the top back up to speed. A Rose by default |
| **Iron Ring** | A glowing ring is hammered onto the top and makes it heavier for this round. A Finger Heart by default |
| **Fireball** | The top is a ball of fire for 8 seconds: much faster, and every hit costs the others double. A Rosa by default |
| **Twins** | Two small copies with the same photo jump out and fight for the sender for 16 seconds. A Perfume by default |
| **Giant** | The top grows into a giant for 10 seconds and pushes the others aside. A Hand Heart by default |

## How it works

### Comment to jump in

Any comment throws the viewer's own top into the bowl, with their photo and name on it, even in the middle of a fight.

### Crash into the others

Every top picks a rival and charges. Each hit costs spin and throws sparks, and whoever runs out of spin wobbles and tips over.

### Fallen tops can return

Until the bowl glows, fallen tops are thrown back in by themselves. After that only a gift brings one back, and at the very end of a round it waits for the next one.

### Take the crown

The last top spinning wears the crown into the next round. When the king falls, the crown floats over the bowl and waits for the next winner.

## About the game

Spin Kings puts your whole chat in one stone bowl. A comment is enough: the viewer's photo goes on a heavy metal top, a cord whips it into the bowl and it runs down the wall into the crowd. Every crash throws sparks and leaves a mark on the stone. The ones that lose their spin start to wobble, tip over and lie there for a few seconds before they go back to the rim.

### It gets hotter until one is left

For the first minute, a top that falls is thrown back in after a few seconds, so nobody has to sit and watch. Then the bowl starts to glow. From now on every top slows down faster, and whoever falls stays down. A round takes about a minute and a quarter in a quiet chat and a minute and a half in a busy one. The last top still turning gets the crown and wears it into the next round, where the others go after the king.

### Gifts you can see from across the room

Every gift helps the top of the viewer who sent it. A Rose wraps a burning cord around it and pulls it back up to speed. Other gifts put an iron ring on it, turn it into a fireball, send out two small twins that fight for it, or let it grow into a golden giant. Gifts, likes and knockouts also make a top bigger until the round ends, and it gets a star for every top it knocks out.

### Three halls to fight in

The Forge has hot coals and an anvil on the steps, the Temple has pale stone, golden inlays and a fallen column, and the Ice Hall has blue ice around warm fires. Pick one or let them take turns every five rounds. A raven sits on the rim, watches the fight and flies off when it gets too loud.

### Good with three viewers, good with eighty

When only a few people play, bronze tops of the house fill up the bowl, so there is always a fight on screen. When the bowl is full, new viewers wait for the next round. Nobody has to press anything: the rounds follow each other for as long as you are live.

## What it looks like on stream

<img src="stream.webp" alt="Spin Kings running on a TikTok Live" width="320">

[Watch Spin Kings gameplay](https://cdn.livecade.io/games/spin-kings.mp4)

## What you can configure

- **Bowl** - The Forge, the Temple, the Ice Hall, or a new one every 5 rounds
- **The bowl heats up after** - 45 to 120 seconds. An earlier heat makes shorter rounds
- **Tops in the bowl at least** - 0 to 12. With fewer viewers than this, bronze tops of the house fill the free places
- **Most viewers at once** - 20 to 80. The others wait for the next round
- **Crowns of this stream** - A small board with the three viewers who won the most rounds
- **Language** - Thirteen languages for everything on screen
- **Stream layout** - The game alone, or lower on the screen with room for your camera on top

## Languages

English, Spanish, Portuguese, French, German, Italian, Indonesian, Arabic, Turkish, Russian, Hindi, Romanian, Filipino

## FAQ

<details>
<summary><strong>How do viewers join Spin Kings?</strong></summary>

They write any comment. Their top flies into the bowl with their profile photo on it, even in the middle of a fight. Only in the last seconds of a round does it wait for the next one. They stay in for the following rounds as long as they keep taking part.

</details>

<details>
<summary><strong>Can somebody win without a gift?</strong></summary>

Yes. Everybody starts with the same spin, and the hits and the heat decide the rest. A gift makes a top stronger, and a big one makes it hard to beat, but it is never needed to play.

</details>

<details>
<summary><strong>What happens when only a few people watch?</strong></summary>

Bronze tops of the house join the fight, ten tops in all by default, so the bowl never looks empty. You choose how many, or turn them off.

</details>

<details>
<summary><strong>What happens to a gift sent between two rounds?</strong></summary>

It waits and plays right after the next throw. The same goes for a gift that comes too late in a round to bring a top back.

</details>

<details>
<summary><strong>Do I have to do anything while it runs?</strong></summary>

No. Rounds start and end by themselves. You can end a round early or take a viewer out from the controls if you want to.

</details>

<details>
<summary><strong>Is it heavy for my computer?</strong></summary>

It is a 3D game, so turn on hardware acceleration in OBS or your streaming software. With 60 tops in the bowl it runs smoothly on ordinary laptop graphics.

</details>

<details>
<summary><strong>How do I add Spin Kings to my TikTok Live?</strong></summary>

Add one browser source URL to OBS or TikTok LIVE Studio and go live. The game is a 9:16 vertical overlay, and there is no plugin or app to install.

</details>

## Setup

1. [Create a Livecade account](https://app.livecade.io/register?utm_source=github&utm_medium=cta&utm_campaign=spin-kings)
2. Copy your overlay browser source URL
3. Paste it into OBS, Streamlabs, or TikTok LIVE Studio
4. Pick Spin Kings, set your triggers, and go live

Runs in the browser, so it works on Windows and macOS with nothing to download. [See all TikTok Live games](https://livecade.io/tiktok-live-games/?utm_source=github&utm_medium=readme&utm_campaign=spin-kings).

---

_This repository documents Spin Kings, a hosted interactive game by [Livecade](https://livecade.io/?utm_source=github&utm_medium=footer&utm_campaign=spin-kings). The game runs on Livecade's platform, so there is no source to install here._
