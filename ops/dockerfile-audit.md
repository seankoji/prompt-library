---
name: dockerfile-audit
description: Security and efficiency audit of a Dockerfile
tags: [docker, security, ops]
model: sonnet
version: 1
---

Audit the Dockerfile I'm about to paste. Check for: (1) base image pinning (tag vs digest), (2) layer ordering for cache efficiency, (3) secrets in ENV or ARG, (4) running as root, (5) unnecessary packages or tools left in the final image, (6) COPY vs ADD misuse. For each finding: severity (blocker/major/minor), explanation, and the corrected line(s).
