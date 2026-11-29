---
title: Card-Jitsu
tagline: The Club Penguin game
date: 2026-04-13
description: Lorem ipsum dolor sit amet, consectetur adipiscing elit.
tags: ["personal", "graphic-design", "3d-printing"]
---

Recently, I was reminded of Card-Jitsu, a card battle minigame from Club Penguin. While Club Penguin has since shut down, the game is thoroughly documented on the [Club Penguin Wiki](https://clubpenguin.fandom.com/wiki/Club_Penguin_Wiki), which served as the foundation for this project: recreating Card-Jitsu as a physical card game.

Adapting a digital game to a physical format comes with its own set of challenges. The original game features over 500 cards, far too many for a practical physical deck. I started by writing a Python script to download all card images from the wiki, then sorted them by element and worked towards a well-balanced selection. The final deck consists of 135 standard cards and 40 power cards.

Power cards are arguably the most exciting part of Card-Jitsu. In the digital version, each one triggers a unique animation and grants a special ability. Balancing the standard cards was relatively straightforward, but the power cards proved more complex. Achieving a good spread of abilities while also maintaining color balance and avoiding an excess of high-value cards required a creative solution.

**Fire variant**

I also wanted to recreate the Fire variant of the game. Rather than faithfully reproducing the board game format, where players choose one of six tiles (essentially rolling a die) and move clockwise or counter-clockwise between element tiles, free choice tiles, and Card-Jitsu battle tiles — I opted to simplify it with a custom die:

- 1× Water
- 1× Fire
- 1× Snow
- 1× Free choice
- 2× Card-Jitsu battle

Doubling the probability of a Card-Jitsu battle keeps the pacing closer to the original experience.

For the fire variant the player also gets energy levels. So i needed a way to track these energy levels. I decided to use [this model](https://makerworld.com/en/models/1547536-dixit-voting-dial?from=search#profileId-1625106) and remove the dixit logo.


**Power card solution** 
Designing this die also inspired a second one for the power cards, replacing the element-specific abilities with six abstract powers:

- **+2** The value of your next card has +2 value
- **−2** The value of the opponents next card has -2 value
- **Swap** Exchange high and low cards
- **Bomb** Remove one card from your opponent's hand
- **Block** Prevent the element played this round from being used next round
- **Transform** Change the winning element into the same element as yours

By abstracting away the element references from Block and Transform, and removing color specificity from Bomb, only six distinct powers are needed. This does mean losing the "discard all cards of one color" ability, but in my view, that power was always overpowered anyway.


<div style="display:flex; gap:1rem;">
  {{<model src="/models/fire-card-jitsu-dice.glb" alt="My 3D model">}}
  {{<model src="/models/powers-dice.glb" alt="My 3D model">}}
</div>


**Card backs & packaging**
For the card backs, I used a photograph from the in-game stamp book as the base and overlaid the Card-Jitsu logo. Finally, I designed a custom 3D-printed box to house the deck, generated using the [Snaplock Double-Wide Card Box Insert Generator](https://makerworld.com/en/models/911245-snaplock-doublewide-card-box-insert-parametric#profileId-872224) parametric model.



**Printing**
I printed on A3 paper 300g/m2 laminated.
After printing, i had to cut out each card individually using a paper cutter and then i rounded all the corners using a corner rounding tool.