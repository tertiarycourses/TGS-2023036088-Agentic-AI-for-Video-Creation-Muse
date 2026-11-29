# Courseware Changelog

## v7.2 - 29 November 2026 — Meta Muse edition

- Topic 2 adds the job transformation demo, taken from TGS-2023037472 Business Innovation v67: Tertiary Courses' seven-Short series *From Programmer to Manager of 10 AI Agents* (Episodes 1, 4 and 7 play in the slide), the two three-panel character sheets (the programmer, the HR manager), and the prompt behind the series with the lines Muse needs (9:16, the snapshot chain, an exact clip count). The series' YouTube titles and ids were checked on 29 Nov 2026.
- Lab 7 becomes **Your Own Series in Muse, Sheets to Upload**. Learners make two character sheets, design a 3-5 episode series plan, shoot one clip per episode chained to the sheets (Episode 1 first, then the rest in one batch), cut the series into EP02_v1.mp4 (still the PP Task 3 file), publish it privately and write the adoption plan. New series brief template and a worked example built on the programmer series, with its two sheets.
- Assessment papers unchanged: WA v11 and PP v12, checksums verified. The owner chose to keep the multi-screenshot PP design, recorded in `assessment/owner_waivers.txt`.
- Deck 185 slides; real PowerPoint CLEAN.

## v7.1 - 29 November 2026 — Meta Muse edition

- Assessment: the Practical Performance paper now names the Muse tools and the evidence the Muse labs produce (PP v12, Muse edition); same tasks and A1-A7. The written assessment is unchanged.
- Version bump for the deck, LP, LG and labs (180 slides; real PowerPoint CLEAN).

## v7.0 - 28 November 2026 — Meta Muse edition

- A third edition, alongside Flova + Hermes (v5.x) and Claude + Higgsfield (v6.x), copied from v6.3 and changed through `build/vc_muse.py`. Same Learning Units, Learning Outcomes, TSC K1-K5 / A1-A7 and assessment papers (unchanged, checksums verified).
- Meta's Muse runs the studio: a side chat and a project folder per episode; seven skills installed from one ZIP into `~/workspace/custom-skills/`; new `muse-reference-sheets` and `muse-video` skills (sheets and key frames with Muse Image, 10-second Muse Video clips chained by `snapshot_id`, usage plan, opening first); `video-edit` cuts on Muse's own computer with `edit_episode.py` or packs a ZIP for LahLah Video / CapCut.
- Every Muse fact was tested live on 28 Nov 2026: the tool list and limits; a sheet (1920×1280) → key frame (1152×2048) → clip (720×1280, 24 fps, 10.00 s, with sound) chain with the face held; a custom skill installed from a ZIP; one clip cut on Muse's computer to 1080×1920, 24 fps, 12.04 s, -14.9 LUFS. The deck shows the real outputs and Muse's own QC report.
- Topic 1's Higgsfield tour (Elements, Cinema Studio, Supercomputer) replaced by Muse basics, plans (free, Power US$20, Maximum US$100) and the live demo. Credits and low-res drafting replaced by a usage plan and "pictures first, then clips". Labs 1, 4, 5 and 7 rewritten; Labs 2, 3 and 6 reworded. Prompt Builder, instruction.pdf and the prompt link page rebuilt for Muse.
- FG and AP carry an assessor note mapping the PP paper's Claude/Higgsfield evidence items to Muse. Deck 180 slides; real PowerPoint CLEAN.

## v6.3 - 28 November 2026 — Claude + Higgsfield edition

- Skills extracted from five micro-drama workflows on YouTube (Higgsfield AI, Andy Lo, Roboverse x2, Mira AI). New `reference-sheets` skill (one film look; grey three-panel character sheets with one face; empty three-quarter locations; props in every state; saved as Higgsfield Elements) and `video-edit` skill (LahLah Video through its Claude extension, entirely in Claude with a tested FFmpeg script, or Higgsfield's montage workflow). `storytelling`, `storyboard`, `video-script`, `higgsfield-video` and `platform-publish` upgraded (five story rules and show notes; key frames; scene prompt rules; lock the opening; fix only what is broken; covers and trailers). Skill ZIPs are now built from `build/kit/skills/` at build time.
- Labs 1-5 and 7 updated (seven skills in Lab 1; sheet plan in Lab 3; Lab 4 prompts A-E; Lab 5 cuts v1 with `video-edit`). New `labs/skills/` (8 ZIPs), `labs/instruction.pdf` and the prompt link page `labs/prompts.html`. LahLah Video installs with `--with-claude`.
- New slides: Five Story Rules, One Face per Sheet, Six Lines That Stop the Model Improvising, Three Ways to Cut; the skills table now lists eight skills; the production-run flow and the labs screenshots refreshed. Camera moves come from `editing_room_list_presets` (Higgsfield retired `presets_show`). Deck 188 slides.
- The folder is now `courseware_higgsfield_claude/`. Long YouTube tutorials are cited by title only for learners. Assessment papers unchanged.

## v6.2 - 9 November 2026 — Claude + Higgsfield edition

- Topic 3 now ends with the core ethical issues of GenAI video, before the recap. Slide 173 gives four verified figures: the Arup deepfake call (US$25M / HK$200M); CISAC/PMP Strategy (21% of audiovisual creators' revenue at risk by 2028); MIT Technology Review (3.4 MJ per 5-second clip); and three studios suing Midjourney (Disney and Universal, Jun 2025; Warner Bros. Discovery, Sept 2025). Slide 174 gives seven studio rules: consent, copyright, deepfakes, jobs, bias, energy and labelling (incl. Singapore's 2024 election deepfake ban). The LG gives them their own section; sources were added.
- New slide 7, "Login to LMS and Download Course Material", with the real TMS sign-in screenshot after the Ground Rules. The Topic 3 recap adds an "Accountable" card. Deck 183 slides.
- Day 2 afternoon re-timed: the publishing lecture is 3:00-3:15, Lab 7 keeps its 55 minutes (3:15-4:10), and ethics and the summary run 4:10-4:30.
- The deck now opens in PowerPoint without the "found a problem with content… Repair" prompt: the LMS slide's broken template links (`rIdundefined`) are relinked to lms-tms.tertiaryinfotech.com, and `presentation.xml` is in schema order. The build fails if either fault returns.
- Assessment papers unchanged.

## v6.1 - 9 November 2026 — Claude + Higgsfield edition

- Topic 1 restructured: history of AI, then the impact of AI on video (Owl & Co., Billboard, Business Insider and Higgsfield figures) and five use cases (AI movie, micro-drama, singer, influencer, marketing video) with YouTube examples played in the slide (PLANET HELL plus four Shorts).
- New Higgsfield basics before storytelling: the home page, models, the free-trial sign-up (light panel, larger affiliate button), characters, locations and props, the AI Director casting call, Elements, Cinema Studio (four setting panels, 480p drafts to 1080p) and Supercomputer (approval card, skills); a go-deeper slide citing docs.higgsfield.ai and Metics Media's beginner tutorial.
- Storytelling principles, then "Claude + Higgsfield", the agent slides, the connector tools and a new Mac/Windows LahLah Video install slide before Lab 1; after Lab 1, Claude instructs Higgsfield to make the references and the "Ah Ma's Love Letter" demo plays embedded in the deck (offline MP4) with its LahLah Video timeline.
- Screenshots supplied by the trainer cropped to remove names, bookmarks and account details; tutorial-slide captures were left out.
- Lab 7 is now a mini capstone: each learner's own short film from idea to a private upload, exported as EP02_v1.mp4 for PP Task 3; Episode 2's brief is kept as an optional idea. PP and WA papers unchanged.
- Day 1 re-timed (lab minutes unchanged; lunch 12:45-1:45). Deck 180 slides; LP, LG, FG and AP carry a 6.1 version row.
- QA fixes: labs home-page screenshot re-captured (free trial and affiliate disclosure), Soul 2.0 priced at 0.125 throughout, an 80-credit trial budget, the Lab 7 capstone prompt reflowed, and the Learner Guide Markdown figure order corrected.

## v6.0 - 8 November 2026 — Claude + Higgsfield edition

A second variation of the course; the Flova + Hermes edition (v5.0) stays in use alongside it (`../courseware_flova`). Same LU1-LU3, LO1-LO3 and TSC K1-K5 / A1-A7.

- Topic 1 adds the Claude video studio: skills, the Higgsfield MCP connector, projects, the idea-to-upload pipeline and the Higgsfield sign-up.
- Higgsfield sign-up uses the trainer's affiliate link (higgsfield.ai?fpr=alfred-d0d32b), disclosed on the slide, labs home page, LP, LG and README: free 3-day Plus trial with 100 credits (card needed; renews to Plus unless cancelled).
- Topic 2 replaces Flova with Claude + Higgsfield: the connector's tools, the production run, reference stills, 64 camera presets, the scene prompt formula, the Prompt Builder, draft low-res then upgrade the keepers, credits, micro-drama platforms; a case study of the AI music video 过来人 The OGs with the YouTube video embedded (PowerPoint online video); LahLah Video and CapCut.
- Topic 3 replaces Hermes with Claude Skills (six skills, SKILL.md anatomy, install and call), publishing to TikTok and YouTube with AI labels, and updated emerging-tech and adoption content.
- Seven labs (new Lab 1: set up the Claude studio). Each ships a README PDF, a prompt page, prompts PDF, mock assets (skill ZIPs, templates, samples, six practice clips) and an evidence checklist; labs home page and Prompt Builder; no Markdown in labs/.
- Assessment v11: WA questions word for word as v10; WA model answers updated for the Claude and Higgsfield tools (Q2 first point, Q5 technologies) and lab numbers; PP keeps 3 tasks on A1-A7 with screenshot and video-upload evidence.
- Deck 163 slides (superseded: 180 in the 9 Nov update), with screenshots of each interface and LahLah Video v1.1.0 (white theme, CapCut-style layout, Claude Desktop extension); LP, LG, FG and AP regenerated.

Affected artifacts: PPT/PDF, LP, LG (DOCX/PDF/Markdown), FG, AP, assessments, labs, README.

## v5.0 - 8 October 2026

- Realigned to the approved Course Proposal and course page: three Learning Units (LU1-LU3) and Learning Outcomes LO1-LO3 verbatim; TSC Video Editing-4 (MED-MPN-4005-1.1) Knowledge K1-K5 and Abilities A1-A7 now stated on the slides (Learning Outcomes, K and A list slides, a per-topic LO/K/A slide) and in every document.
- Topics renamed to the published outline: Creative Strategy and End-to-End Video Production with Agentic AI; AI-Assisted Video Editing, Storytelling and Quality Assurance; Workflow Optimisation, Industry Compliance and Emerging Video Technologies.
- New content: history of AI; agentic AI vs AI agents; anatomy of a single AI agent; principles of video creation (story structure, script, storyboard, shot sizes, angles and movement, characters, composition, sound, captions); quality issues; edit types; editing standards (legal and broadcast); post-production work plans; the Flova video agent (Elements, Creative Brief, checkpoints, credits, micro-drama structure); story and technical review; parameters and solution types; Hermes Agent (install, skills, Skills Hub, plugins, MCP, profiles, SOUL.md, Kanban, cron); connecting Flova through its Agent CLI; industry standards; remedial action plans; emerging technologies and adoption.
- Six connected labs on one financial-planning micro-drama series (Kopi & Coins: "The Rainy-Day Tin", "Daniel's Bonus"), each with README, prompts, templates, samples and evidence checklist (MD + PDF).
- Deck redesigned (142 slides) on the design system shared with Agentic AI Applications with Codex; house admin slides reused; speaker notes carry the Learner Guide explanations.
- New Facilitator Guide and Assessment Plan; the AP annexes carry the WA and PP questions, model answers, minimum evidence and marking rubrics.
- Assessment v10 (supersedes the v9 papers on Drive dated 26 Sep 2026): WA 5 questions (K1-K5), PP 3 tasks (A1-A7 — A7 was unassessed in v6/v8); Competent / Not Yet Competent.
- v4.0 deck, documents, labs, build scripts and images archived locally.

Affected artifacts: PPT/PDF, LP, LG (DOCX/PDF/Markdown), FG, AP, assessments, labs, README.

## v4.0 - 16 September 2026

- Simplified the two-day course around practical video creation and removed low-level contracts, schemas, hashes, codecs and implementation metrics from the PPT.
- Rebuilt the visual deck to 129 slides across four topics, with four new photographic course visuals and more prompt, storyboard and before-after examples.
- Added practical prompt-engineering guidance covering audience, subject, action, setting, camera, style, format, continuity and focused revision.
- Consolidated eight technical labs into four connected creative labs: first video, tools and skills improvement, five-agent Kanban production, and one-minute micro-drama.
- Added Researcher, Scriptwriter, Video Creator, Auditor and YouTube Publisher profiles, private upload guidance and a paused publishing schedule.
- Added a series bible, character bible, six-shot storyboard, character-consistency prompts and episode-continuity review.
- Regenerated the PPT/PDF, Learner Guide DOCX/PDF/Markdown, Lesson Plan DOCX/PDF, lab Markdown/PDF resources and demonstration videos.
- Archived the v3.0 deck and lab package locally before publication.

Affected artifacts: PPT/PDF, Learner Guide DOCX/PDF/Markdown, Lesson Plan DOCX/PDF, Labs, README, slide map and practical slide inventory.

## v3.0 - 15 September 2026

- Replaced the active n8n workflow with Hermes Agent across the PPT, Learner Guide, Lesson Plan and eight Labs.
- Added official Hermes Desktop setup, MiniMax-M3 configuration, credential isolation and live trial/quota verification.
- Added the FRAME-CUT video prompt engineering framework and copy-ready prompts in Markdown/PDF.
- Added governed Remotion, Manim, Higgsfield and FFmpeg tool routing plus reusable Hermes video skills.
- Added custom brand, tone and style controls with a runnable branded-video skill and sample MP4 evidence.
- Added research, video, independent review and YouTube upload agent contracts, durable Kanban dependencies, human approval hashes and idempotency.
- Added private YouTube upload preparation and a paused Hermes cron publishing workflow.
- Rebuilt and visually reoriented the 200-slide deck with a new Hermes production-control cover image.
- Archived the v2.0 courseware and lab package locally before publication.

Affected artifacts: PPT/PDF, Learner Guide DOCX/PDF/Markdown, Lesson Plan DOCX/PDF, Labs, README, slide map and technical-anchor inventory.

## v2.0 - 29 August 2026

- Rebuilt the two-day course around an evidence-led n8n agentic-video workflow.
- Added eight connected labs, technical QA, human approval and controlled YouTube release evidence.
- Published the verified package to Drive, LMS-TMS and learner-safe GitHub.
