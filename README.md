# narrative-generation

Generate sponsor-aligned sports narratives from game and player/team data.

## What it does
- Maps sponsor brand keywords to a theme
- Uses a theme-specific story package (story classes, story types, rulesets, templates)
- Generates story candidates via SQL, scores them, adds context, and outputs publishable story drafts

## Core concepts
- **Theme**: predefined set of brand-aligned keywords
- **Story Class**: narrative lens (ranking, streak, trend, highs, LTW, heat score)
- **Story Type**: specific, queryable version of a story class defined by scopes (stat, team, player, time, game)
- **Ruleset**: scoring rules to rank/filter candidates
- **Template**: fixed language pattern to render a story draft

## Workflow (high level)
Sponsor → Keywords → Theme → Story Package → SQL Candidates → Scoring → Context → Draft → Review/Publish
