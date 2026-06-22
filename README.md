# Prompt Library

Personal Claude prompt collection. Use the /pl slash command in Claude Code to browse and load prompts.

## Structure

Each prompt is a Markdown file with YAML frontmatter:

```yaml
---
name: short-slug
description: One sentence describing what this prompt does
tags: [tag1, tag2]
model: sonnet   # haiku | sonnet | opus
version: 1
---
```
