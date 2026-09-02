---
title: "Tap Hurling"
summary: "A 3D mobile hurling game in Godot — free-taking, a football mode, and a goalkeeper that actually reads the shot."
status: "in progress"
weight: 10
date: 2026-08-05
tech: ["Godot 4.7", "GDScript", "Blender", "Android"]
links:
  repo: ""
  demo: ""
---

A one-thumb hurling game built in Godot 4.7, aimed at Android. You strike from
the hand and try to put the ball over the bar or past a keeper, with wind and
distance working against you.

## What's interesting about it

The **goalkeeper** is the hard part. Rather than scripting a fixed set of saves,
the keeper reads the incoming shot and commits, with its ready stance and get-up
authored in Blender and only the arm reach solved in code — so the hurley meets
the ball instead of the pose being reconstructed from a pile of tuning constants.
Getting there involved an earlier from-scratch rebuild proposal that was reviewed
and turned down in favour of something much smaller.

A **wind system** perturbs flight, so the same strike doesn't produce the same
result twice. Scores, unlocks and settings persist through a save system, and the
whole thing is wired together with an event bus rather than nodes reaching across
the tree for each other.

## Where it is

Playable, and being extended: a heat meter, training classes and a **football
mode** are landing as independently shippable phases. Google Play Games Services
is scaffolded behind a seam, with the real integration planned and not yet done.

Private repo for now.
