---
layout: page
title: RiskLens
description: Film a room and see what could fall in an earthquake, with the exact frame as evidence and FEMA-linked next steps. Built for the Meta Global AI Developer Hackathon.
img:
importance: 3
category: AI/ML
github: https://github.com/selcuksntrk/risklens
github_stars: selcuksntrk/risklens
---

I live in Istanbul, where an earthquake is a question of when. RiskLens turns a one-minute phone video of a room into a list of things that could fall, tip over, or block the way out, and links each finding to next steps from FEMA E-74 guidance.

It is a visual check, not a building inspection. It says nothing about structural safety.

Built during the Meta Global AI Developer Hackathon (Indie Developer track, theme "Build for Your World"), October 26 to November 4, 2026.

## Pipeline

Each model does one job, and code checks the result at every gate:

1. **Plan:** Muse Spark 1.3 studies still frames and decides which objects matter in this kind of room.
2. **Track:** SAM 3.1 follows those objects through the video, so every finding points to a real box on a real frame.
3. **Survey:** Muse Spark 1.3 separates what it could see from what it could not, such as a hidden wall fixing.
4. **Next steps:** a FEMA E-74 lookup tool supplies sources, and a step with no verified source is withheld.
5. **Film again:** a new video is compared with the first, requiring the same object and a visible change.

## Evaluation

- **Test rooms:** hazards were planted and written down in advance for three test rooms, and 13 of 14 were found. Control items placed to test false alarms were not flagged.
- **Hypersim scenes:** 16 attempts on five scenes produced 0 failures and 0 false confirmations on the negative controls.
- **Automated tests:** 73 backend and 14 frontend tests run against mocked model APIs.

These are test scenes and one real home, so no accuracy on real homes is claimed.

## Engineering

- Idempotent uploads and a bounded job queue.
- Per-call budget reservations with a daily cost cap. A run costs about $0.30.
- Session-scoped privacy: videos are deleted after 7 days.

**Stack:** React/TypeScript, FastAPI, ffmpeg, Meta Model API, Modal.

[Demo video](https://youtu.be/2tA6bLuztSk) · [GitHub repository](https://github.com/selcuksntrk/risklens)
