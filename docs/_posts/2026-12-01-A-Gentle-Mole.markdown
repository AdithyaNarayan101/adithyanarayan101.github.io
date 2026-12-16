---
layout: post
title:  "A Gentle Mole: studying social deduction games"
description: A two-player social deduction game for studying deception and deduction.
date:   2026-12-01 09:00:00 +0000
categories: Neuroscience
---

TLDR: Designed a (maybe novel?) social deduction game, called A Gentle Mole, to study what makes someone good (or bad) at deception and deduction. Think mafia but without the talking, so every move is an explicit choice, making it tractable to model. Below, I explain the motivation, game design, and preliminary results testing if my choices follow an ideal observer’s beliefs. If you just want to play the game, click [here](https://adithyanarayan101.github.io/agentlemole/)!

## 1. Why study social deduction?

As far back as I can remember, I’ve always loved social deduction games. Though I find it stressful to play, I enjoy watching a game of mafia (or werewolf) play out. There's imperfect information: the civilians don't know exactly what transpired at night. There's incomplete information: the mafia have different goals from the civilians, and the civilians don't know who they are. These simple conditions elicit fascinating behavior. The mafia must deceive without tipping the others off, and the civilians must play detective without getting themselves assassinated. The abilities required to play a game of mafia are the same that underlie much of our social cognition: coordinating with others, convincing them to do what you want, being wary of what others are trying to manipulate you into doing. In other words, lying, and being lied to.

![](/assets/gentle_mole_figs/image_areyoubeingrealrightnow.png){: style="display:block; margin:0 auto; width:350px"}

## 2. Why not just study Mafia?

For years now, the idea to study people and artificial agents playing a simplified version of mafia as a way to probe our capacity for theory of mind has been rattling around my head. But why not just study Mafia? Mafia is too uncontrolled: language, non-verbal cues, coordinating with multiple players, and a very low rate of decisions/time (games can take over an hour, and you make ~5-10 real decisions). My goal was to keep what makes Mafia interesting, and remove everything that makes it unmeasurable.

The key aspects of mafia that I wanted to preserve were: hidden roles, hidden moves, deception, and voting decisions with consequences. The solution I settled on was to design a game that kept these features but where each move is a (binary) choice, so that we can easily measure and model behavior.

## 3. A Gentle Mole: a 2-player social deduction game

In A Gentle Mole, two players run a series of operations together. Each player is secretly assigned a role, either loyal agent or Mole. In each game, there may be one Mole, two Moles or no Moles, and neither player knows the other's role. Each round, both players secretly play support or sabotage (fail) on an operation.

**Screen as Loyal Agent:**

![](/assets/gentle_mole_figs/image_screen_agent.png){: style="display:block; margin:0 auto; width:65%"}

**Screen as Mole:**

![](/assets/gentle_mole_figs/image_screen_mole.png){: style="display:block; margin:0 auto; width:65%"}

Only the final result of the operation is shown. An operation passes only if both chips pass, and loyal agents’ chips sometimes misfire, so a failure could be sabotage or bad luck. These accidents make every failure deniable. The Moles need a target number of failed operations before the last round; if that never happens, the Moles lose. Once the target is reached, there's a showdown: A loyal agent wins by accusing a Mole, but loses by accusing a loyal partner. A Mole wins by staying hidden and unaccused, or by revealing to a fellow Mole so both win, but loses by revealing to a loyal partner. Since there can be 0, 1, or 2 moles, players have to be careful both when accusing and when revealing.


**Showdown screens (left: as Loyal Agent, right: as Mole):**

<div style="display:flex; gap:16px; justify-content:center; align-items:center; margin-bottom:15px;">
  <img src="/assets/gentle_mole_figs/image_showdown_agent.png" style="height:140px; width:auto; max-width:48%; object-fit:contain" alt="Showdown as Loyal Agent">
  <img src="/assets/gentle_mole_figs/image_showdown_mole.png" style="height:170px; width:auto; max-width:48%; object-fit:contain" alt="Showdown as Mole">
</div>

My hope is that this game will let us quantify what makes someone good / bad at social deduction. A few possibilities for what makes someone better: 

- Deeper (higher-order) theory of mind, making them better detectives.
- Better at planning when to lie, making them better deceivers.
- Less egocentric bias (e.g. good players can separate their knowledge from what's public knowledge or what the other player could possibly know).

## 4. Results: What makes someone good or bad at deception and deduction?

I played ~50 games of this (against a somewhat rational bot) and 10 games against another human to run some preliminary analyses. The games only take a minute or so each. Here are a few simple analyses to show that we can differentiate between "good" and "bad" gameplay:

We can compute a Bayesian observer's belief, given some assumptions about the opponent, of P(opponent is a Mole). These assumptions include the rate at which chips misfire and a Mole’s strategy for when to sabotage. Given this, the model then computes on each turn: how likely is everything I've seen so far if my opponent is a Mole, compared with if they're loyal? We can then see if the actual player's choice matches what the perfect observer's belief would predict in a few ways.

**Result 1:** As a loyal agent, during the showdown phase (when you're asked if you'd like to accuse the opponent), we can check how my choice to accuse matched what you’d expect from the perfect observer’s suspicion of the opponent.

![](/assets/gentle_mole_figs/image_accuse.png)

Each dot is the choice on a particular showdown. Games where the opponent was a Mole are shown in red, and games where they were loyal in blue. You can see that my decisions on average tracked the perfect observer’s belief (I typically only accused when P(opponent is a Mole) > 0.5). Even my false alarms (wrong accusations: blue dots where I accused) tended to happen because the evidence pointed toward the opponent being a Mole, rather than because I misjudged the evidence. On the other hand, I do seem to have ‘missed’ a couple of Moles (red dots where I did not accuse, bottom right of the plot) that looked pretty guilty.

**Result 2:** As a Mole, during the showdown phase (when you're asked if you'd like to reveal that you're a Mole), we can check if I chose to reveal only if I believed the opponent was also a Mole.

![](/assets/gentle_mole_figs/image_reveal.png)

P(reveal) increases with P(opponent is a Mole): In most cases, I tend to only reveal myself as a Mole if the evidence points towards the opponent also being a Mole. Here too there were interesting failures: I sometimes hid even though the evidence clearly suggested that the opponent was a Mole (orange dots, bottom right).

**Result 3:** We can check whether a choice to purposefully sabotage an operation (choose "fail") is likely to occur only when doing so would not tip off the opponent. To be more specific, if I think my opponent is not likely to get super suspicious of me, I can afford to sabotage. But, if I think my opponent is likely to get very suspicious of me, then I should lie low. This only applies when I think my opponent is loyal. If I think my opponent is also a Mole, the logic changes, which makes for a neat test of second-order theory of mind.

![](/assets/gentle_mole_figs/image_sabotage.png)

P(sabotage) decreases with the perfect observer’s estimate of the opponent’s suspicion of me (which I call “heat”). This suggests that I do keep track of how suspicious I must appear to the opponent and use that to inform when I sabotage. You can see that I rarely sabotage when the heat goes above 0.5.

Overall, I find these super preliminary results encouraging! I think this paradigm, with some tweaks, can offer an interesting window into deception, deduction, theory of mind, and social cognition more generally. 

## 5. Future directions

- **Extending this to a multi-player game: [The Molecule](https://adithyanarayan101.github.io/agentlemole/tasks/the-molecule.html?mode=standard).** This engages the same computations as the 2-player version, but further requires collaboration, more memory, and potentially reveals a player’s theory-of-mind depth.
- **Play more human-vs-human games:** here, the data is from me playing a bot with a fixed strategy that I designed on a game that I designed, which is…not ideal. I also played my wonderful partner, and that was quite fun! Studying many human vs human games would let us see how people adapt to each other’s strategies, and what makes some people better than others at deception and deduction.
- **Improve the model:** right now, the model makes certain assumptions (like what the other player’s accuse/reveal threshold is, what their typical sabotage rate is, etc.). Iterating on both the game design and the model to better capture actual human players’ beliefs and policies is important.
- **Improve game design:** Make it more engaging and more informative of human social cognition, while also keeping it simple enough to quickly learn (maybe one day simple enough for animals to play!)
- **Study artificial agents:** Studying RL agents or LLMs playing this game to get at how these computations might be implemented.

*Disclaimer: I’m a novice when it comes to studying social cognition, so I might be reinventing the wheel or missing obvious confounds here. If you have any feedback or thoughts, please reach out! I find the general approach of studying [complex behavior using games](https://www.nature.com/articles/s41562-024-01878-9) fascinating (inspired by other great studies, like [this one on multi-step planning](https://www.nature.com/articles/s41586-023-06124-2) and [this one on navigation](https://www.nature.com/articles/s41586-022-04486-7)), and I especially like the challenge of designing a game that’s complex enough to capture real behavior, yet simple enough to study thoroughly.
