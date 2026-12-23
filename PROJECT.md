# RAÏ NOIR — Project Index

Read this first every session. At session end, update **Status**, **Open** and **Next**, and add one line to **Log**. Keep this file under ~200 lines: when the Log grows, collapse old entries into one line each.

## 1. What it is
RAÏ NOIR is a single-file browser arcade game (a side-scrolling beat 'em up) themed on Raï music and Algeria/Oran, and a companion to the *RAÏ NOIR* album. It runs in a 384×224 canvas inside an arcade-cabinet frame, with touch controls on phones and gamepad support, in three languages (en / fr / ar).

- Live: https://7mz410.github.io/RAI_NOIR/ (GitHub Pages from `main`)
- Repo: https://github.com/7mz410/RAI_NOIR (public; GitHub doesn't allow "Ï" in repo names)
- Made for Hamza's friend Lennart in Belgium, who also contributes.

## 2. Commands
- `npm run serve`: serves the game at http://localhost:8777/index.html. Port 8766 is taken by Creative Studio.
- `npm test`: runs `tests/smoke.js` (Playwright, default Chromium), or `node tests/smoke.js [url]`. Exit code 1 means a failure. Last result: 104/104 green (2026-10-21).
- `sh tools/fetch_hf_art.sh`: vendors Higgsfield art into assets/ (already done on gta-oran-vendor).

## 3. Layout
- `index.html` (~645 KB): the whole game: CSS, engine, scenes, sprites, audio and i18n. There is no build step. The only external dependency is Google Fonts (Bungee, Press Start 2P, Noto Kufi Arabic).
- `gta.html`: redirect to `index.html?demo=gta` (the GRAND THEFT AUTOTUNE: ORAN demo).
- `tests/smoke.js`: the release check. It drives every menu and story scene in all 3 languages and clears every level, the server farm, the boat shooter and HELL.EXE.
- `audio/`: one track per level/scene (all level-matched to -12 LUFS), `vv01–08` voice lines, `pads/`.
- `assets/`: bg, spr (sprite atlases), chars, portraits, covers, story, intro, fmv, video (mp4 + webm pairs), ui, shots, art, plus scene folders (amor, adieu, mumya).
- `docs/`: character sheets, marketing art, sprite-gen pose references. Not loaded by the game.
- `sprites_backup/`: originals, then `after_magenta/` and `after_repack/` snapshots. Don't delete it.
- `Emails/`: saved GitHub/PR emails (untracked).
- `../RAÏ NOIR.zip` (85 MB): old backup. Don't delete it.

## 4. Engine map (inside index.html)
- Scenes live in `SC`: `boot, title, select, stagesel, sound, k7, tape, opts, cheats, credits, cont, gift, stinger, sawna`; levels `stage1–stage8`; `payne` (server farm, bullet time); `shoot` (boat shooter). Cine scenes are flagged `isCine`.
- Story order: 7 stages. Oran, Cairo, Amor Haram, server farm (takes stage4's slot), Marseille, the dream, boat (shooter then deck), then STAGE 7 · FINALE = hell + lift + jannah (`part:1` levels: no poster, KEEP GOING between parts), credits, stinger, gift, title.
- Start: Sawna logo, title, START = fighting in Oran. The intro is in the menu (STORY SO FAR · INTRO). Save: `saveProgress` at every stage start (`rainoir-save`); title asks CONTINUE / NEW GAME.
- Hero: always Cheb. K7 and Aicha are NPCs that unlock on the title when met (`metChar`, `rainoir-met`).
- Nokia: `sms(from,txt,{call})` queues a 3310 text (`PHONE`, `phoneUpdate`, `drawNokia`). SKITS entries with `sms:1` go there; max one story popup per level.
- Side quests: SKITS entries with `stop:'id'` (retro, spider, tata, nadia) stand in the level; walk up + A (`stopsUpdate`, `drawStops`, `STOPSHOUT`).
- Navigation: `go(scene)` / `fadeTo`. Runs: `newRun()`. Levels: `startLevel`, `spawnEnemy`, `bossIntro`, `updateWaves`. Skits: `SKITS`, `checkSkits`, `skitDraw`.
- Language: `setLang`, `tr`, `frIt`; strings in `FR_T` / `AR_T`. For Arabic, `text()`/`wrapText()` set `ctx.direction`. Cine scenes show the Arabic as a subtitle above the English line.
- Persistence (localStorage): `saveColl`, `saveOpt`, `saveCheat`, `unlockCrew`, `unlockDecks`.
- Audio: `playMusic`, `musicURL`, `sfx`, `tone`, `noise`; cassettes `mkTape` / `tapePlay`.
- Backgrounds: `buildFromImages` (176 px eased cross-fades at seams).
- Test hook `window.__rr` exposes `SC, G, go, step, press, held, killAll, skipSkits, setState, setLang, newRun, player, scene, stageState`. The smoke test depends on it, so keep it.
- Theme: one dark arcade look by design. Tokens are in `:root` (`--void --cab --bezel --chrome --neon --mint --dim --pixel`).

## 5. Rules
- Smallest diff that works. Fix the root cause, and grep every caller first.
- Run `npm test` before saying "done", look at screenshots, and say plainly what wasn't checked.
- Hamza approves every delete, push and deploy. Lennart may change Hamza's audio tracks freely; mention it, don't flag it.
- No Google Drive desktop app. Upload through the Drive MCP, or ask Hamza.
- Story writing: max one popup per level; the rest goes on the Nokia or in the decor. Cutscenes use the longer "Sunday" wording (Lennart's call, Oct 20). No jokes about queer people. Every changed line needs FR and AR.
- Real people: only with consent (Retro Cassetta, Wililah and 3phaz said yes). No real politician's face, except SHAYTAN.EXE (N atlas: deliberate political parody, Hamza's call 2026-10-22; tell Lennart). The credits carry a parody disclaimer.

## 6. Team
- **Hamza** (director / owner): vision, story, art, music, copy and assets; playtests on real devices; approves what ships.
- **Lennart**: co-builder; opens PRs (Oct 18 mega-branch, PR #3) and owns audio mastering.
- **Claude** (lead engineer + QA): reads this file, builds, tests and keeps this file current. Haiku workers do sweeps (the "أحمد التبّاع" agents).
- **Workflow:** goal, then a 1–3 line plan, then Hamza's yes, then build, smoke test and screenshots, then Hamza playtests, then commit, then update this file.

## 7. Skills
- Always: `conductor` (voice, build, design, crew rules). `hamza` is the older equivalent.
- Per task: `replica-test` (test plans, extending smoke.js), `code-review` / `simplify` (after change sets), `animate` (hit feel, transitions), `impeccable` / `ui-ux-pro-max` (menus, HUD, touch UX), `banner-design` / `design` (promo art), `run` (drive the game locally).
- Skip: threejs, gsap, scroll-reveal, modern-web-design, replica-recon/architect/brand.

## 8. Story canon (short)
- Intro: Mama (the motherboard) makes Cheb; Vocoder Versace flops; Aldi's fake streams; Cheb goes home to Oran for three months in the real world.
- Oran: K7 shows Cheb around; fixers attack; they hide in Sawna Rec (Retro, the haggle, the rare-K7 hunt against the hipster from Brussels). Currency: dinar (DA).
- Cairo: no Aicha yet. Mama's signal is weak, because every like costs her power.
- Marseille / Le Décolonial: Aicha (Cheb's sister) is introduced; Khalil prompts Cheb into the club for wedding music; Nadia gives the Carte de Séjour tape. A police raid follows, and Cheb has no passport (he is a prompt), so the crew gets him out on the boat.
- Thread: Mama = god, Plaiboy Aldi = the devil, both Cheb's training data. Side quests: Retro (end of Oran), Hoodie Man, Tata, Nadia. Bro Gawdat runs the Cyber Cairo net café.
- Boat: Benghazi to Oran, one stage (flare-gun shooter, then the deck). Then the FINALE: HELL.EXE: PLAIBOY ALDI becomes SHAYTAN.EXE on the drop at 1:23 or at 30% hp. Beating him starts the Adieu piano, which plays on through Jannah (no fights), the ending and the credits.
- Amor Haram: the song is the clock. When it ends, the cabaret closes and ending B plays, unless the love phone was beaten.
- Every stage clear builds a 9:16 share poster. A hit-chain counter shows hype words at 5–80 hits.

## 9. Status (2026-11-10)
- PR #10 merged: whole songs, Zizou loops, finale music flow, new covers/title/story art. Smoke 104/104 on the merged branch; all `assets/` refs exist. Lennart's clean-slate rebuild (`fable/`, Oct 22–23) lives only on branch `rebuild/fable`, not on main. `bloopers` is already handled (tape set to 'none', skipped to gift).

### Older status (2026-10-21)
- Playable end to end: 8 levels, server farm, boat shooter, menus, cassettes, cheats and credits, in 3 languages. `main` has PR #5 (Streamline) merged; issue #4 settled by it.
- SHAYTAN.EXE uses `assets/chars/N/N_atlas` (n_0..10 = e_aldi_0..10) with a reveal glitch; fallback is recoloured Aldi. Untracked: `Emails/`, two N reference PNGs.
- Many stale local branches (ahmad-1..4, integ, pr3, pr-3, gta-oran-vendor, a worktree branch). Prune only with Hamza's ok.

## 10. Open
**Decisions for Hamza and Lennart**
- Server farm (`SC.payne`): there is no game over at 0 lives.
- Shooter (`SC.shoot`): unlimited free continues; it never reaches `SC.cont`.
- In story mode the server farm takes stage4's slot, so ZIDANE is playable only from stage select. Is that intended?
- RESET SAVE keeps options and language. Is that intended?

**Known bugs / polish**
- Heavy media: unlockDecks loads yalla.mp3 into both decks, unlockAudio primes every tape video on the first tap, and kick() bypasses MBLOB for rainoir.
- `assets/video/bloopers.mp4` is missing, so the reel is skipped.
- FR: menus, Sound Room and many combat shouts still show English (story lines done 12-22).
- AR missing for: Rumi Cairo lines (3), bullet-time hellIntro line, FINALE · PART 2/3, THE LIFT — GOING UP.
- SHAYTAN size now equals Aldi's; maybe bigger? A dark bar under "x3" seen once at reveal (unconfirmed).
- PR #5 lines need FR/AR. Draft from tata 01/02 (Oran darija, not reviewed) is in the 2026-10-21 session scratchpad as pr5_i18n_v2.json; Hamza reviews before it goes in. Check: "جوج" should be "زوج", "UNC K7" = "عمي K7"?
- Nokia LCD at 4px: line 2 of a long text looked overprinted in a screenshot; check on a phone.
- Bro Gawdat now has a speaking role: confirm consent.
- Arabic needs a native-speaker pass. Lines changed in the Oct 19 flow pass still need FR/AR.
- Won't fix: Press Start 2P draws small accents on capitals (É).

## 11. Next
1. Hamza and Lennart playtest on real phones.
2. Settle the Decisions above.
3. Fix the Known bugs list, then a performance pass on low-end phones (media first).
4. Native Arabic pass and the FR catch-up.

## 12. Log (one line per session)
- 10-16: git init, package.json, smoke test; GitHub Pages live; bug sweep 1 (9 fixes); 558 darija strings; sprite pass 1 (magenta cleanup, 2px repack).
- 10-17: sprite pass 2 (165 leftover pieces cleared); camel redrawn by Hamza.
- 10-18: HELL.EXE final level (Matrix intro, Neo dodge); Amor Haram clock; story continuity pass; share posters and hit chain; Higgsfield art vendored.
- 10-19: flow pass (story text ~1,900 to ~1,150 words; duplicate `cairo:` skit key fixed); PR #3 merged (audio at -12 LUFS); sweep 2 (44px targets, overlaps, stageDraw crash, 200 AR strings).
- 10-20: PROJECT.md restructured. Lennart's PR #5 (fight first, Nokia, side quests, save, one boat stage, 7-stage finale).
- 10-21: PR #5 merged by Hamza; dead code removed (oranDetails, STORYCAST lookup in startLevel); AR stage list ends in الفينال; smoke 104/104.
- 10-21/22: Lennart's playtest passes (PR #6): 6 stages, Jump through the boat, Cairo boss on Voodoo, Nokia v2, darija club lines, DUCK.EXE, difficulty ramp. Details in the section below.
- 10-22: agents لولي 01–05: pause/D-pad + haggle label, FR stale strings + continue screen, SHAYTAN design doc, reveal glitch, N atlas wired (political parody, Hamza's call); smoke 104/104; pushed.

## Lennart playtest passes Oct 20–22 (merged from claude/gta-oran)
### Streamline pass (Oct 20): fight first, the Nokia, side quests
- Start: Sawna logo, then the title. START = you are fighting in Oran within seconds. The Vocoder Versace intro is in the menu (STORY SO FAR · INTRO).
- Save: every stage start is saved (`rainoir-save`). START on the title asks CONTINUE / NEW GAME when there is a save.
- Hero: you are always Cheb. Unc K7 (Oran) and Aicha (Marseille) stand in the levels and talk; meeting them unlocks them on the title (`rainoir-met`). No follower.
- Popups: max one story popup per level. Everything else is a text on the Nokia (bottom right, you keep fighting): Mama, nephew Yacine, Plaiboy Aldi, Khalil. Mama's Cheba Warda moment is a Nokia call.
- The thread: Mama = god, Plaiboy Aldi = the devil, both just Cheb's training data. In the dream they finish each other's text: "I'M THE HALF OF YOU THAT PRESSED SEND." / "AND I AM THE HALF THAT WAITS."
- Side quests (walk up + A, or walk past): Retro Cassetta at the end of Oran (real art: `assets/chars/retro_74.png` cut from his sheet, swoosh painted out; popup art `assets/story/retro_stall.webp`), the Hoodie Man (Cairo), Tata and Nadia (Marseille). The others hang as polaroids on the wall.
- Bro Gawdat runs the net café in Cyber Cairo ("BE KIND TO IT. IT LEARNS FROM YOU, LIKE A CHILD.").
- Boat: Benghazi → Oran is one stage now: flare-gun shooter first, then the deck fight. Marseille goes straight into the dream.
- New/changed lines need FR/AR.

### Solid-first pass (Oct 21)
- Chain now: Oran → Cairo → Cyber Cairo → Marseille → (club boss down: Habibi's "Jump" starts) → the run → flare-gun shooter on "Jump" → Mama on the deck → hell.exe → Rumi → Jannah. 6 stages.
- Parked (code stays, not in the chain): the dream (7elm 7ram + bullet time), the lift, all side quests (`SIDEQUESTS=false`).
- Oran: one popup, one text, one Unc K7 line. Texts moved to Cyber Cairo and the boat. Aldi + Mama "two halves" texts are on the boat now.
- Before Marseille, CALL A FRIEND brings the family (Unc K7, Aicha). Yalla Soundsystem only appears from the Marseille club on.
- Story start: the old Oran VHS (5 s, skippable) opens the run, then the fight.
- Levels end with their song: in Oran, Cyber Cairo, Marseille and the boat, the boss is cued ~38 s before the track ends. Reach it early and the selecta seeks the track to the drop ("PULL UP!"); slow players get the boss where they stand. No offline track after Oran.

### Oct 22 pass
- Cairo: zomby plays almost to the end (boss cued 8 s before the track ends). El M3alim is the end boss on "Voodoo", entering at 62 s where the little voice starts (drop at 69 s), then the rottweilers. The Hoodie Man / TIRIRIRI skit is the one popup, right before him. The Feed boss and the camel wave are out of Cairo.
- Cut for now: Rick Rumi (hell goes straight to Jannah), the Zomby client and Amm Shisha in the café. Bro Gawdat stays.
- Difficulty ramp per stage (`RAMP`): Oran .7 → Cairo .85 → Cyber Cairo .95 → Marseille 1.05 → boat 1.15 → hell 1.35 → Jannah 1.45 (enemy HP and damage to you).
- Nokia v2: status bar (signal, battery = Mama's power), "1 NEW MESSAGE" first, sender icons. Mama's Cairo radio and Aldi's "theme night" are texts now.
- Marseille: Cheb answers the club in darija on KOs (`SLANG.club`). DUCK.EXE (an original glitchy rubber duck) shows up once in wave 1, quacks, and crashes itself.
- Title: drops in `assets/ui/title_heroes.jpg` (text-free hero art) and overlays the exact logo `assets/ui/logo_v3.png`. Until that file exists the old title art shows.

### Oct 22 evening pass
- Finale = one dream: after the boat deck he falls asleep on the nets → 7ELM 7RAM (Part 1, the dream, with the real Cheb GPT cameo and Aldi/Mama "two halves" texts) → the red thread becomes Mama's cable → HELL.EXE (Part 2) → JANNAH.EXE (Part 3) → he wakes up in Oran's port: "A DREAM? THE CLOUD? MAKTOUB." Heaven/hell stays ambiguous on purpose. The bullet-time shooter (payne) and Benghazi are out.
- Hell: SPECIAL = bullet time when the SLO-MO bar is full (fills with hits). Fewer, faster waves; no shadow El M3alim. Aldi's last entrance and the SHAYTAN.EXE turn are letterboxed full-screen moments (`epic()`).
- Cyber Cairo: corniche → street → cabaret. The café is a door with Bro Gawdat (`assets/chars/gawdat_idle.png`, cut from his sheet); punch at the door = inside, PC 7. Boss: WIGGZ.AI ("THE CATFISH FARM · SAMIA WAS A PROMPT") instead of a second Algo Riddim/Feed.
- Oran → plugin → mumya (comeback panels and the offline track are out). The VHS lands on the Oran corniche.
- Walk bounds: Cairo yMin 174, hell 172 (no walking on buildings).
- Fixed: the boss-KO white flash froze over the stage-clear screen (flashA didn't decay in the clear state).
- Credits: LENNART THIENPONT AKA LAMARTINE PONCH; art direction Bader Shashit, Hamza Abu Ayyash, Lamartine Ponch.
- Music chain: zizou → mumya → zomby → voodoo → amorharam → warda → zidane → jump (Marseille boss → shooter) → mama (deck) → helm7ram (dream) → poete (hell) → adieu (Jannah, ending, credits).
- Oct 22 (later): the dream is a short bit, not a level: two 7ELM 7RAM panels (the real Cheb GPT passes by) + two "two halves" panels (Aldi, Mama → the cable) on helm7ram, which slides (4 s crossfade) into Poète maudit du bled at HELL.EXE (STAGE 6 · FINALE), then JANNAH (PART 2). The thesis is on screen once in the ending: "MAMA AND ALDI WERE JUST WHAT HE WAS TRAINED ON. THIS TIME HE PICKED WHO TO LISTEN TO."
- First screen of Oran is pure brawling: enemy one-liners start at screen two and come less often. Marseille joke pools thinned (ally, tote: 5 lines each; no pronoun/safe-space jokes). Aicha is labelled "YOUR LITTLE SISTER".
- Oct 23: songs play whole. No outro seek on stage clear, no "pull up" skips; a song that runs out during play starts again from the top (Oran: Zizou loops, Offline is gone). Finale: the dream's trap song (helm7ram) carries into HELL.EXE, Poète maudit takes over at the third wave, the SHAYTAN turn sits on Poète's real drop (1:23 into the track), then Adieu (piano) for Jannah, the ending film and the credits. Oran: the crowd loves him first (selfies, camera flashes); the A.I. allegations come in the last two waves.
- 11-10: reviewed Lennart's work since Oct 22; smoke 104/104; PR #10 merged to main.
- 11-10 (2): ran the game headless on main: title, stage1, stage2 render, no console errors, no failed requests. Still needs real-phone playtest.
- 12-22: branch `claude/afwerking-v85`: smoke test logs on to PC 7 (stage3 had been red since v81, the game itself was fine); 66 FR story lines added (DRAFT, needs a native read); drive HIT counter no longer under the K7 counter; the bullet-dodge tip in HELL.EXE goes before Khalil's text. Smoke 104/104. Not tested on a real phone.
- 12-22 (v86): two new skits. Marseille = VHS tape (`marseille_tape`) between the YALLA panel and the level; Jannah = animated pixel art (`jannah_tape`) before the level. Both are silent files: the song plays from the deck and runs on into the level. Lines sit in `TAPESUB` (EN/FR/AR; FR and AR are DRAFT, need a native read). Old panels stay as fallback (`marseilleMsg`, `adieuPanels`). START skips.
- v87: comic bubbles show up to 10 lines (the booker and hoodie jokes lost their punchline), the phone waits until an NPC has finished talking and bubbles pause while it is open, touch hint no longer covers SLO-MO, FR/AR draft for the booker line.
- 12-22 (v86) audio: twelve tracks remastered, ten from Lennart's WAVs (incl. `offline`, which plays after Zizou, in the comeback and in the lift) (bass in mono below 120 Hz, light EQ of max 1.5 dB, true-peak-safe limiting, long silences at the end trimmed; Adieu's stereo phase fixed, it lost ~4.5 dB in mono, now ~1). Starts are unchanged, so level cues still fit. `zizou` (Suno title: Cheb27) and `zidane` (Zinedine (Remix)) have no matching WAV, so they were remastered from the earliest mp3 we have. Needs an ear check. Marseille no longer preloads the unused `helm7ram`.
- 12-22 (v88): Lennart's phone playtest: the Nokia covered the fight. It is now a flat strip under the HUD bar (312x32, two lines), above the fighters' heads; boss and enemy bars stay visible. The Nokia texts now have AR (8) and the two missing FR lines (DRAFT, need a native read). Smoke 110/110.
- 12-23 (v89): automatic playthrough of the whole game with real buttons (EN/FR/AR, phone size). Fixed: a softlock (an enemy killed by a knee in a grab could stand up again on zero health, could not be hit, and the wave never ended); HELL.EXE fire pillars, embers and red tint were drawn without the camera, so past the first screen you were hit by invisible fire; lift floors now also come when the song restarts; gunmen in the dream no longer back out of the picture. Layout: every banner sits in the band under the HUD instead of over the faces, one message at a time (phone > banner > shout > combo), long lines wrap, floating text stays on screen, one combo counter instead of two, stage clear stays beside the poster, the idle thumb-stick fades after first use. No new text. Smoke 110/110. Not yet played on a real phone.
