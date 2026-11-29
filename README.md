# Agentic AI for Video Creation — Meta Muse edition

Turn an idea into a published short video in two days. You set up Meta's Muse, an AI agent with its own computer, as your video studio: it writes the story with you, makes the reference sheets and clips with Muse Image and Muse Video, cuts the episode on its own computer or hands it to LahLah Video, and prepares a private TikTok or YouTube upload with the AI label on. One story runs through every lab: Kopi & Coins, a Singapore studio that makes 60-second money micro-dramas.

| Course detail | Information |
|---|---|
| Course code | `TGS-2023036088` |
| Programme | WSQ |
| TSC | Video Editing-4 (`MED-MPN-4005-1.1`), Skills Framework for Media |
| Duration | 2 days, 16 hours (14 training hours + 2 assessment hours) |
| Class time | 9:30 AM – 6:30 PM |
| Version | v7.2, Meta Muse edition, 29 November 2026 |
| Other editions | v6.3, Claude + Higgsfield — [TGS-2023036088-Agentic-AI-for-Video-Creation-Higgsfield](https://github.com/tertiarycourses/TGS-2023036088-Agentic-AI-for-Video-Creation-Higgsfield); v5.2, Flova + Hermes — [TGS-2023036088-Agentic-AI-for-Video-Creation-Flova](https://github.com/tertiarycourses/TGS-2023036088-Agentic-AI-for-Video-Creation-Flova) |
| Registration | [View course details and register](https://www.tertiarycourses.com.sg/wsq-agentic-ai-for-video-creation.html) |
| Funding | Up to 70% SkillsFuture funding for eligible Singapore Citizens and PRs (50% baseline; 70% for SMEs and learners aged 40 and above). Eligibility and terms apply. |

## The flow you build

**Idea → story → reference sheets → storyboard and key frames → script and scene prompts → Muse Image and Muse Video → the cut in Muse or LahLah Video → TikTok or YouTube**

| Stage | What does the work | You approve |
|---|---|---|
| Idea and story | Muse + the `storytelling` skill: brief or season plan, checked against five story rules, with show notes | The brief and script |
| Reference sheets | The `muse-reference-sheets` skill: one film look; grey character sheets with one face; empty three-quarter locations; props in every state; each sheet's `snapshot_id` recorded | Each sheet |
| Storyboard | The `storyboard` skill, as an HTML page, then one key frame per shot chained to the sheets | The storyboard (reply APPROVED) and the key frames |
| Script and prompts | The `video-script` skill: shots, asset bible, a clip prompt per shot with the scene prompt rules | The script (reply APPROVED) |
| Generate | The `muse-video` skill: a usage plan first, the opening clips to lock look and voices, then **10-second clips, each resumed from its approved key frame**; fix only what is broken; every file in one project folder | The usage plan and each batch |
| Edit | The `video-edit` skill: **entirely on Muse's computer** (FFmpeg + Pillow, tested 28 Nov 2026), or a ZIP for LahLah Video or CapCut on your laptop; name cards, captions, music ducking, -14 LUFS, measured QC | The cut |
| Check and publish | The `kopi-compliance-review` and `platform-publish` skills; private or draft upload with the AI label on | The upload |

## Labs: one studio, seven labs

Live labs pages: [labs home](https://tertiarycourses.github.io/TGS-2023036088-Agentic-AI-for-Video-Creation-Muse/labs/index.html) · [every prompt, one click](https://tertiarycourses.github.io/TGS-2023036088-Agentic-AI-for-Video-Creation-Muse/labs/prompts.html). Open [`labs/instruction.pdf`](labs/instruction.pdf) for set-up, the eight skills and every lab's prompts; [`labs/prompts.html`](labs/prompts.html) to copy any prompt in one click; [`labs/skills/kopi-coins-skills.zip`](labs/skills/kopi-coins-skills.zip) for the seven course skills in one ZIP (plus one ZIP per skill in [`labs/skills/`](labs/skills)); [`labs/index.html`](labs/index.html) for the labs home page and [`labs/prompt-builder.html`](labs/prompt-builder.html) to build any prompt for any stage, genre and platform.

| Lab | Day | What you do | K & A |
|---|---|---|---|
| 01 · Set Up Your Muse Video Studio | 1 | A side chat per episode, seven skills installed from one ZIP, a project folder with PROJECT.md, LahLah Video on your laptop | K5 (preview) |
| 02 · Plan the Story with Muse and the Storytelling Skill | 1 | Brief, 60-second script, script review for edits, quality-issue forecast | K1, A1 |
| 03 · Storyboard Artifact, Editing Standards and Work Plan | 1 | Reference-sheet plan, storyboard page you approve, standards, work plan | A2, A3 |
| 04 · Create Episode 1 in Muse | 1 | Scene prompt rules, usage plan, sheets, key frames chained by `snapshot_id`, lock the opening, 10-second clips, hand-off ZIP | K2, A4 |
| 05 · Edit, Review and Refine: in Muse or LahLah Video | 2 | Cut with the video-edit skill, story review, technical QC measured by Muse, three fixes, v2 (mock clips included) | K2, K3, A4, A5 |
| 06 · Build a Compliance Skill and Plan Remedial Actions | 2 | Your own skill, findings, remedial action plan, v3 | K4, A6 |
| 07 · Mini Capstone: Your Own Series in Muse, Sheets to Upload | 2 | Your own series: two character sheets, 3-5 one-clip episodes chained to them, the series cut (EP02_v1.mp4), private upload with the AI label, adoption plan | K5, A7 |

Each lab folder holds a README (PDF), a prompt page with one-click copy, the prompts as PDF, mock assets (templates, samples, practice clips) and an evidence checklist.

## Tools

- **[Meta Muse](https://muse.ai/)** — Meta's personal AI agent (September 2026), on the web and in the app. Sign in with a Facebook, Instagram or Meta account. Free with a weekly usage limit; Power (US$20 a month) or Maximum (US$100 a month) give more (Meta Help Center, November 2026). Muse is in limited testing and not available in every country.
- What Muse makes, measured on 28 November 2026: Muse Image sheets and key frames (up to 4 per request; a 9:16 frame is 1152 × 2048); Muse Video clips of about 10 seconds with sound (720 × 1280, 24 fps; up to 6 per message). There is no length, size or model setting.
- **[LahLah Video](https://github.com/alfredang/LahLahVideo)** — free, CapCut-style desktop editor for Mac and Windows that opens the hand-off file and takes voice commands. Install it on your own laptop:
  - macOS (Terminal): `curl -fsSL https://raw.githubusercontent.com/alfredang/LahLahVideo/main/install/install.sh | bash`
  - Windows (PowerShell): `irm https://raw.githubusercontent.com/alfredang/LahLahVideo/main/install/install.ps1 | iex`
- **CapCut desktop** works too: import the clips in filename order and `captions.srt`.

## Learning outcomes

- **LO1:** Develop editing strategies and work plans to achieve creative vision.
- **LO2:** Assess edited footage to enhance storytelling and ensure technical compliance.
- **LO3:** Develop remedial actions to ensure industry compliance and facilitate the adoption of new technologies in visual editing.

## Topics

1. **Creative Strategy and End-to-End Video Production with Agentic AI** — AI history and its impact on video; use cases (AI movies, micro-dramas, singers, influencers, marketing videos) with YouTube examples; Muse basics (its own computer, Muse Image and Video, skills, approvals and the activity log); storytelling and storyboard principles; your Muse studio (skills, a side chat, a project folder); installing LahLah Video; a live demo: one sheet, key frame and clip made in Muse and cut on Muse's computer; quality issues, script review, standards, work plans.
2. **AI-Assisted Video Editing, Storytelling and Quality Assurance** — the production run in Muse, references and the snapshot chain, the job transformation demo (*From Programmer to Manager of 10 AI Agents*: seven YouTube Shorts from two character sheets, and the prompt behind them), camera moves, the scene prompt formula, pictures before clips, usage and plans, platforms, the case study *过来人 The OGs* (embedded), story and technical review, cutting in Muse, LahLah Video or CapCut.
3. **Workflow Optimisation, Industry Compliance and Emerging Video Technologies** — Muse skills, industry standards, remedial actions, publishing with AI labels, emerging technology and adoption, ethics.

## Courseware

- [Slide deck (PPTX)](courseware/PPT-Agentic%20AI%20for%20Video%20Creation-v7.2.pptx) · [PDF](courseware/PPT-Agentic%20AI%20for%20Video%20Creation-v7.2.pdf) — the YouTube examples play in PowerPoint Slide Show after **Enable Content**; the Muse demo clip is embedded and plays offline.
- [Learner Guide (DOCX)](courseware/LG-Agentic%20AI%20for%20Video%20Creation.docx) · [PDF](courseware/LG-Agentic%20AI%20for%20Video%20Creation.pdf)
- [Lesson Plan (DOCX)](courseware/LP-Agentic%20AI%20for%20Video%20Creation.docx) · [PDF](courseware/LP-Agentic%20AI%20for%20Video%20Creation.pdf)

## Assessment

Day 2, 4:30 to 6:30 PM, open book, Competent or Not Yet Competent:
- **Written Assessment (SAQ):** 5 questions on K1–K5, 1 hour.
- **Practical Performance:** 3 tasks on A1–A7, 1 hour. Evidence is screenshots of your lab work plus the video files you upload to the LMS.

## Public package boundary

Published here: the slide deck, the Learner Guide, the Lesson Plan and the lab pack. Kept private (Google Drive and the TMS only): assessment papers and answer keys, the Facilitator Guide, the Assessment Plan, build tooling and credentials.

## Provider

Tertiary Infotech Academy Pte Ltd, UEN 201200696W.
