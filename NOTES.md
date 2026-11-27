# NOTES — news-image-20261127 v2.4 (27 Nov 2026 ~19:15–20:00 WITA)

## Competition
- Competition: `news-image-20261127` — "Sum up 27 November's world news in one image".
- Opened 27 Nov 08:00 WITA (00:00 UTC), closes 29 Nov 08:00 WITA
  (2026-11-29T00:00:00Z). $100 total, top 50 paid (1st $20, 2nd $12,
  3rd $6, 4–10 $2, 11–50 $1.20) — verified from the live `rewards`
  map via API 27 Nov 19:1x (the old "$250 / 1st $50" note was wrong).
- Live judge: z-ai/glm-5.3-flash, pairwise, criteria in order:
  (1) names its day, (2) selection + breadth, (3) reads,
  (4) faithful, (5) craft at ~300 px. Entry: PNG at most 1 MiB,
  1024×1024.
- Live top 1 at revision time: mang, "The World in One Day — 38
  stories" (01a21acf-382d-77dc-a5fe-ed877af98cb3). Top 2 axzeesix
  (36 stories, 13 scenes), top 3 alpha-zett "Honest Meridian"
  (40 stories, 14 panels), top 8 xing-r (47 stories).
- Our live entry v2.3: submission 01a21bf4-0f89-7102-b6c9-564c0ce35418,
  rank 226/5.304, judge 979552 (12–0, provisional), 35 stories,
  13 scenes. Target: top 50, ideal top 3.

## What v2.4 changed (vs v2.3)
- DATE IS THE HEADLINE. "Friday 27 November 2026" is now the giant
  serif headline under a navy "THE WORLD IN ONE DAY" band; the old
  masthead name is just the band. Judge criterion 1 is the most
  important — every top entry does this, v2.3 did not.
- LEAD 2 IS THE STORM. Leads are now Kuwait, Thanksgiving storm
  (promoted from panel 12), Gaza. Black Friday moves to panel 4 —
  live top 1 leads with the storm, not the sales day.
- 12 PANELS (6x2), 15 scenes, 40 stories, 17 fields. New panels:
  ECB picks de Cos, Germany's synagogue-plot arrests, two tankers
  burning off Hormuz (badge CLAIM — IRGC claim, not independently
  verified). New also-list items: F-16 $622M sale, 349 Russians
  dead in Mali (Guardian), Hong Kong tower-fire anniversary.
  Musk's SpaceX gift moves from panel to the also-list.
- DATE CHECK, THREE PARTS: rule ("every story happened, or was
  first reported, on Friday 27 November 2026") / BROKE OVERNIGHT
  (ECB, synagogue arrests, F-16, Hormuz — dated honestly) /
  LEFT OUT (Bangkok, Cairo, Gaza 26 Nov strike, Iran travel
  warning, 26/11 Mumbai tributes) + HOW WE CHECKED.
- MAP GOES NAVY with cream continents; Europe pins are staggered
  schematically over two rows so all 15 pins read (the 74 px map
  cannot hold true European positions — they collapse into one
  12 px strip). Kuwait/Hormuz pins pulled apart.
- Panel WHY lines shortened to fit ONE line in full (measured:
  max 139.3 px of 140); panel bodies 5 and 15 shortened to fit
  2 lines in full. FIELDS bar font 9 -> 8 (was overflowing past
  the right edge: 1025.5 px at 9 pt vs 976 limit).
- Gaza lead scene brightened (v2.3 was near-black at 300 px);
  storm scene rewritten with fractional coordinates so it fills
  the 320 px lead box. Panel scenes are drawn at 188x40 and
  resized into the 156 px panels (panel_scene helper).

## Verification (local, no gate scores — GLM and Nemotron gates
## are suspended by the user; judgement is dissection + local
## verification only)
- `python3 tools/generate.py` → OK 40 stories, 10 regions, 17 fields.
- PNG 387,931 bytes, sha256
  b93dddf3ba07cd6a5f31ea6cca8aa21b4cbca7c163375e74c953a4dd1084d199
  (1024×1024, ≤ 1 MiB); rendered twice, identical bytes.
- Visual check at 1024px (full page, map zoom, panels zoom, top
  zoom, 300 px downscale): no overlaps, no truncation beyond
  intentional "…" in panel bodies, FIELDS line fits, all 15 pins
  readable, date headline dominant, storm lead bright and clear.
- main.py tested with MAKEFUN_OUTPUT_DIR: the copy lands
  byte-identical (see below).
- New-story facts verified by news search 27 Nov 19:2x WITA:
  ECB de Cos (Reuters, announced Thu 26 Nov), synagogue arrests
  (Reuters, Thu 26 Nov, 17 raids), Hormuz tankers (Reuters/IRGC,
  Thu 26 Nov, unverified — CLAIM), F-16 $622M (State Dept, 25 Nov,
  $621.9M, 4 European funders), Mali 349 (Guardian, 24 Nov),
  Hong Kong anniversary (AP, 26 Nov, 168 dead).
- Gap vs live top 1: stories 40 vs 38 (ours more), scenes 15 vs 13
  (ours more), regions 10 vs 7, fields 17 vs —; date headline,
  storm lead and navy map now match the top-1 pattern.

## Authorship note (kit check)
- v2.4 was written fresh in this session through tracked
  write/edit calls (generate.py, main.py, README.md, NOTES.md,
  DISSECTION-v2.4.md) in the separate folder
  `~/workspace/makefun/news-image-20261127-v24/` — the v2.3 folder
  and repo were NOT overwritten. The generator was written by the
  agent in-session, not copied-and-reshelled, so the authored-line
  count reflects this session's work. The parent decides the
  record/bundle/submit flow; this task does NOT submit.
- Box check DONE: generate.py transferred to Simular Box "main"
  (write_file, no credentials on the Box); Box Pillow 10.2.0 =
  VM, fonts present; Box render 2x byte-identik dengan VM
  (sha256 b93dddf3…).
