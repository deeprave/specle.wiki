# Changelog

Completed Specle changes are recorded here as human-readable summaries.

## 2026-11-17 — Establish Specle skill blueprints

Specle now has a canonical skill-blueprint inventory, a matching active local inventory, project guidance, and a documented workflow for installing and maintaining its skills.

The change added the reusable skill and steering blueprints under `src/specle/`, installed the matching active inventory under `.agents/`, documented the normal, abbreviated bugfix/refactor, and spike lifecycles, and added the initial Python installer foundation. Final verification passed `pytest`, `ruff check .`, `ruff format --check .`, and `ty check`; all 22 installed skills matched their source blueprints.

The next planned work is the `specle-cli` change, followed by versioned JSON contracts and delivery policy support.

Source: [`summary.md`](https://github.com/deeprave/specle/blob/main/.specle/specs/202611171130-add-skill-blueprints/summary.md)
