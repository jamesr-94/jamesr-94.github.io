---
title: "GAA Pickems"
summary: "Bracket predictions for the GAA football championship — four provincial draws, private leagues, chips and a live leaderboard."
status: "in progress"
weight: 30
date: 2026-04-10
tech: ["TypeScript", "React", "Express", "Supabase", "PostgreSQL"]
links:
  repo: ""
  demo: ""
---

A full-stack pick'em for the GAA football championship. You fill in brackets
across the four provincial championships — Connacht, Leinster, Munster and Ulster
— then track how your picks hold up as results come in.

## What's in it

A React and TypeScript single-page app on the front, an Express REST API behind
it, and Supabase underneath for auth and Postgres. Reads that don't need the API
go straight to Supabase through the JS SDK with row-level security doing the
gatekeeping; anything privileged goes through the API, where middleware verifies
the JWT and asserts that the user in the route is the user holding the token.

Beyond the brackets themselves there are **private leagues** you can create and
join, a leaderboard, archived and hidden tournaments, and **chips** — one-shot
modifiers like a score double, limited per tournament.

## Where it is

Working, with the schema evolved over sixteen migrations. Private repo, not
publicly deployed yet.
