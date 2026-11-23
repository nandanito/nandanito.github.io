---
layout: post
title: "What a world model predicts, and the small one I am building"
excerpt: "The term world model now covers at least four different kinds of system. This is a map of them, the minimal latent world model I am building to test ideas at laptop scale, what its first honest evaluation showed (it cannot yet track its own agent), and the one experiment that survived a review of my plan for it."
modified: 2026-11-23
category: writing
tags: [QMI Lab, World Models, Evaluation, Methodology]
author: nandan
comments: false
share: false
---

*Status, before anything else: active development at laptop scale. The model
described here does not work yet, and the numbers below say so. The research
direction in the last section is planned, not started.*

"World model" is used for a video generator, a 3D scene generator, a
reinforcement-learning agent's internal simulator, and whatever a language model
may or may not hold inside its activations. These systems predict different
things, and most disagreements about whether a model "understands the world" come
from not saying which one is meant.

<!--more-->

## Four things the term covers

The useful question to ask of any of these systems is: what does it predict, and
can an agent act in it?

| Family | Examples | What it predicts | Actions |
|---|---|---|---|
| Latent dynamics for agents | PlaNet, DreamerV3, Dreamer 4, TD-MPC2 | The next compact latent state and reward, given an action | Central |
| Latent prediction without pixels | V-JEPA 2 | Embeddings of masked or future video | Added afterwards from a small amount of robot data |
| Generated worlds | Genie 3, NVIDIA Cosmos, Sora; World Labs' Marble and Atlas | Pixels over time, or a persistent 3D scene | From none (Sora) to camera motion (Atlas) to controls (Genie) |
| Implicit world models | Othello-GPT, state probing of language models | The next token; any state is emergent | The actions are the tokens |

**Latent dynamics.** The line that starts with Ha and Schmidhuber's 2018 paper
and runs through PlaNet and Dreamer learns a small state that summarises what the
agent has seen, and a transition function that moves that state forward given an
action. The agent plans or trains inside this learned simulator. The model is
judged by whether decisions made in imagination hold up in the real environment.
Dreamer 4 took this far enough to obtain diamonds in Minecraft from offline data
alone.

**Latent prediction.** The JEPA family drops the pixels. It predicts the
embedding of what comes next, on the argument that most pixel detail is
unpredictable and not worth modelling. V-JEPA 2 was pretrained on more than a
million hours of video and then given an action-conditioned predictor trained on
a small amount of robot data, enough to plan simple manipulation.

**Generated worlds.** These produce what a person can look at. Genie 3 generates
an interactive scene in real time from a prompt. Cosmos is NVIDIA's open family
aimed at synthetic data for robotics and driving. World Labs works on space
instead of time: Marble produces persistent 3D scenes, and Atlas, announced in
September 2026 and opened to everyone in November, is described by the company as
one model pretrained on text, images, video and 3D that generates up to a minute
of camera-controlled video and reconstructs the scene as gaussian splats. Every
published figure for Atlas is World Labs' own. There is no paper, model card or
code, so I cannot evaluate it beyond the claims. More generally, I found no
independent benchmark that covers these systems side by side.

**Implicit world models.** Othello-GPT was trained only on move sequences, and
its activations turned out to encode the board. The original result needed
nonlinear probes; a linear readout came later with a better choice of basis. The
open question is how much of this carries over to language models tracking state
in text.

The four families answer different questions. A system can generate a convincing
minute of video and still be unusable for planning, because nothing requires its
frames to follow from an agent's actions. A Dreamer-style model can plan well in
a state nobody could look at. When someone says a model has a world model, the
first thing to ask is: of what, for whom, and tested how?

## What I am building

A minimal latent dynamics model, small enough to train and take apart on a
laptop. It has a convolutional encoder, a recurrent state-space model (a
deterministic recurrent state plus a stochastic latent, with a prior that
predicts without seeing the observation and a posterior that does), a decoder, a
reward head, and a cross-entropy-method planner that searches over imagined
action sequences. With planning by search and no learned policy, it is closer to
PlaNet than to DreamerV3. The environment is a point mass that has to reach a
goal, seen only as a 64×64 image.

Two more strands sit beside it: a JEPA-style predictor on the same kind of
images, and a probing study of whether a small transformer trained on a text
grid-world tracks a position it is never shown.

I chose this family because it is the only one where I can control everything:
the environment's true state is known, every component can be replaced, and a
full run takes hours, not weeks.

## What the first audit found

I scaffolded this project in March and came back to it in November. It ran, and
its tests passed. An audit found that it would have produced results that meant
nothing:

- The reconstruction loss was hardcoded to zero. The latent state was trained on
  a consistency term and reward alone, so nothing tied it to the images.
- The planner added the output of a value network that nothing had trained.
- The rollout evaluation fed the model the real frame at every step. It measured
  one-step error and called it rollout divergence.
- The text world printed the agent's coordinates in every observation. A probe
  for position would have read them off the tokens.

The tests had only checked tensor shapes. A shape test cannot tell a model that
learns from one that trains on the wrong objective.

I fixed these, added tests for behaviour (does every component receive gradient,
does a seeded run repeat exactly, does an open-loop rollout ignore future
frames), and replaced the evaluation. The new one gives the model five real
frames, then only actions, and compares what it imagines against what happened.
It reports two reference points: the error of a model that keeps seeing frames,
and the error of repeating the last frame, which any model that has learned
dynamics must beat.

## What the first honest run showed

After 4,000 training steps (8% of the planned budget), on 20 evaluation episodes:

- In 75% to 90% of imagined frames, no agent is visible at all.
- Where one is visible, its position error at five steps is 0.17 in world units,
  against 0.066 for repeating the last frame.
- The agent is visible and within the goal radius of its true position in 10%
  of episodes at the first imagined step. The usable horizon is zero.

So the pipeline is now correct and the model is not yet good. I have three
suspects, none tested: too little training; a pixel loss in which a 29-pixel
agent is a small term next to 4,096 pixels of background; and a gap between the
planner-driven frames it trains on and the random-action frames it is evaluated
on. The old evaluation would have printed a small number here and I would have
moved on.

## What comes next at this scale

1. Run the full training budget and test the three suspects one at a time.
2. Move the prediction target from pixels to latents, in the JEPA manner, and
   judge the model by probing its imagined states for the true position. This
   also merges the two image strands into one model.
3. Run the text-world probe with the state hidden, with control tasks, a
   random-network baseline and an intervention test.

## Outlook: matching the latent to the physics

The frontier systems are trained on data and compute I cannot match, so the
question I can usefully ask is one whose answer depends on structure, not scale.

The recurrent transition in a Dreamer-style model can represent any dynamics and
assumes nothing about them. My first version of the plan was a broad thesis:
that a latent world model predicts further ahead, and recovers faster when the
environment changes, if its transition has the mathematical structure of the
physics it models, tested in three stages from classical mechanics to a quantum
system. I put that plan through my own review and an adversarial review by a
second model. It did not survive in that form, for three reasons:

- The point mass is a poor test. Away from its walls its dynamics are linear, so
  any model identifies them.
- My measurements could not separate structure from capacity, and one of them
  quietly ignored the frames where the model had lost the agent.
- The final stage, a quantum circuit as the transition function, would be
  simulated classically at the sizes I can run, so it could say nothing about
  quantum advantage either way.

What is left is one experiment, stated in advance. A driven, damped pendulum,
trained on its true state. After a change in inertia or damping that the model
was not trained on, does a Lagrangian transition (positive-definite mass matrix,
dissipative damping) recover its prediction horizon from fewer transitions than
an unstructured one? It is compared with a fitted physical model as the
reference, a residual network and a small recurrent network, on identical
adaptation data and tuning budgets. Images, harder mechanical systems and the
point mass wait until that gives a result I can interpret. A negative result
would reject this implementation on this benchmark, and nothing wider.

This builds on established work: Lagrangian and Hamiltonian networks with
control and dissipation have existed for years (DeLaN, Dissipative SymODEN), and
model identification after abrupt changes has been studied with sparse
regression. The pendulum experiment is a way to find out where structure pays in
a world model, with baselines taken from that work.

Further out is the case where the world is itself quantum: a small simulated
system observed only through measurement records. That needs a proper
measurement model before it is a world model at all, since a model that filters
incoming records is not yet one that can predict future ones, and a March 2026
paper already learns conditional quantum states with structured updates. I am
keeping it as a direction, not a plan.

## Compute

The pendulum experiment runs on a laptop. Two later steps do not. Probing
larger open models with the same evaluation needs a high-memory GPU by the hour.
And if the quantum direction becomes a plan, simulating a system's density
matrix grows as 4<sup>n</sup> in the number of qubits, so multi-seed sweeps at 8
to 12 qubits with noise need a rented GPU.

I intend to fund that stage through small research grants and compute credits,
and I would welcome a collaboration with a group working on structured dynamics
models or quantum control. The laptop-scale results, including the misses, will
be the basis for any application. If this overlaps with your work, the
[contact page](/contact/) has the channels I read.
