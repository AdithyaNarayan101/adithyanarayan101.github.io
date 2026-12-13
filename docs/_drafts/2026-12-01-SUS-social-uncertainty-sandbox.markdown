---
layout: post
title:  "S.U.S: Studying theory of mind using a social deduction game"
description: 
date:   2026-12-01 09:00:00 +0530
categories: Cognitive Science
---

TLDR: Designed a (maybe novel?) social deduction game, called A Gentle Mole, to study what makes someone good (or bad) at deception and deduction. Think mafia but without the talking, so every move is an explicit choice, making it tractable to model.

## Social deduction? 

<image they don't know that we know they know we know>

< Are you being real right now?>

As far back as I can remember, I always loved social deduction games. Though I find it stressful to play, I enjoy watching a game of mafia (or werewolf) play out. There's imperfect information: the civillians don't know exactly what transpired at night. There's incomplete information: the mafia have different goals from the civilians, and the civilians don't know who they are. These simple conditions elicit fascinating behavior. The game requires the mafia to deceive without tipping off the others, and the civilians to deduce without being assassinated. There's something incredibly interesting in our ability to play mafia. 

For years now, the idea to study people and artificial agents playing mafia as a way to probe our capacity for theory of mind has been rattling around my head.  The  computations required to play a game of mafia are the same that underlie much of our social cognition: coordinating with others, convincing others to do what you want, being wary of what others are trying to manipulate you into doing. In other words, lying, and being lied to. 

## Why not just study Mafia?

- Mafia is too uncontrolled: language, non-verbal cues, coordinating with multiple players, and a very low rate of decisions/time (games can take over an hour, and you make ~5-10 real decisions). 

- I want to get rid of all these complexities, while preserving the few key aspects of mafia:  to play well, each player must make decisions that take into account the priveleged knowledge they have and their model of their opponent's beliefs. 

- My solution is to design a game where each move is a (binary) choice, so that we can easily measure and model behavior. This will hopefully let us quantify what makes someone a good / bad player. A few possibilities: Better detectives => increased depth of theory-of-mind. Better deceivers => better at planning when to lie. Better player=> less egocentric bias, while worse players might not separate their knowledge from what's public knowledge or what the other player might possibly know. 

## Double Agent: A 2-player social deduction game

In Double Agent, two players run up to 15 operations together. Each player is secretly assigned a role, either loyal agent or Mole, so there may be one Mole, two or none, and neither player knows the other's role. Each round, both players secretly play support or fail on an operation worth 1–3 stars. Only the result is shown, and loyal chips sometimes misfire, so a failure could be sabotage or bad luck. A Mole needs 5 stars of operations to fail; if that never happens, the Moles lose. Once 9 stars have failed, there's a showdown: A loyal agent wins by accusing a Mole, but loses by accusing a loyal partner. A Mole wins by staying hidden and unaccused, or by revealing to a fellow Mole so both win. 

I played ~ 50 games of this (against a somewhat rational bot) and 10 games against another human to run some preliminary analyses. The games only take a minute or so each. Here are a couple of simple findings to show that we can differentiate between "good" and "bad" gameplay: 

Specifically, we can compute a bayesian observer's belief (given some assumptions about the opponent) of P(opponent is a mole). We can then see if the actual player's choice matches what the perfect observer's belief would predict in a few ways: 

First, as a loyal agent, during the showdown phase (when you're asked to if you'd like to audit the opponent), we can check whether I chose to audit only if I believed the opponent was a mole. 

Second, as a mole, during the showdown phase (when you're asked if you'd like to reveal that you're a mole), we can check if I chose to reveal only if I believed the opponent was also a mole. 

Third, we can check whether my choice to purposefully sabotage an operation (choose "fail") is likely to occur only when doing so would not tip off the opponent. To be more specific, if I think my opponent is not likely to get super suspicious of me, I can afford to sabotage. But, if I think my opponent is likely to get very suspicious of me, then I should lie low * (of course, this is only when I think my opponent is a loyal agent, it's different if I think my opponent is a mole -> which is a neat situation I added to study 2nd order theory of mind).

## ## What's next? Inside Job: Multi-player social deduction game 
In Inside Job, you play alongside a group of agents. One player is secretly the Mole, sometimes you, and everyone else is a loyal agent. Each round, a rotating leader picks a team for a mission. Team members secretly play pass or fail, and a single fail sinks the mission. Only the result is shown, and (just as in double agent) loyal agents' passes sometimes misfire, so a failed mission could be sabotage or bad luck. After each mission, everyone votes on whom to eject. The agents win by ejecting the Mole, or by lasting until the game's final round. The Mole wins if enough missions fail, or if wrong ejections leave the agents unable to outvote it. We can also extend this to a case with multiple moles. 


## References


#