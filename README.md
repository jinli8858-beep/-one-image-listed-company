# 一张图看懂一个上市公司

A Codex skill for creating source-checked Chinese company infographics in a consistent four-section, 9:16 format.

## Use

Install this folder as a skill named `one-image-listed-company`, then invoke it with a request such as:

> Use `$one-image-listed-company` to make a Chinese infographic about NVIDIA using the attached image as the layout reference.

The skill defaults to the latest published full-year figures for the main revenue chart, labels any newer quarterly figures separately, and saves a PNG with source and prompt sidecars. Provide a reference image when a specific visual template should be followed.

## Contents

- `SKILL.md` — workflow, fact-checking, layout, and delivery instructions.
- `agents/openai.yaml` — Codex UI metadata for the skill.
