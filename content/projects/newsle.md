---
title: "Newsle"
summary: "Wordle, but for news headlines — guess the word missing from today's headline, with five tries and forgiving spelling."
status: "in progress"
weight: 40
date: 2026-03-14
tech: ["JavaScript", "React", "Vite", "Supabase Edge Functions", "PostgreSQL"]
links:
  repo: ""
  demo: ""
---

A daily headline guessing game in the Wordle mould. One puzzle a day, five
guesses, and the answer is a word pulled out of a real news headline.

## What's interesting about it

Guessing is **fuzzy on purpose**. The edge function scores each attempt with
Levenshtein edit distance and accepts a near miss — one edit for shorter words,
two for anything ten characters or longer — so a dropped letter or a plural
doesn't cost you a life. The answer never leaves the server: the client asks for
today's puzzle and gets everything except the word, and each guess is validated
server-side.

Sessions are tracked per puzzle so your progress survives a refresh, without
requiring an account.

## Where it is

A Vite and React front end with Supabase edge functions and Postgres behind it.
Built quickly, and it works. Private repo, not publicly deployed yet.
