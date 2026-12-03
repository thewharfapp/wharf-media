# sticky-notes-dont-be-angry — Fri 4 Dec 2026 (PUSH, pitch post #3 of the week)

File: `sticky-notes-dont-be-angry.mp4` (1080x1920, 30 fps, H.264 crf 18 yuv420p, AAC 192k, 7.73 s / 232 frames). Cover: `sticky-notes-dont-be-angry-cover.png` (frame 0).
Format: "Teacher, don't be angry… because I'm so cute" call and response (Proven 3 Dec). Dave + the grumpy login sticky notes on his monitor.

## Caption (Instagram)
My monitor has more sticky notes than screen 🫠

#tradinghumor #daytrader #propfirm #tradingmemes #tradingjournal

## TikTok title
sticky notes don't be angry trader meme too many logins trading tools

## Pinned comment
Which login note has been on your monitor the longest? 👀 Dave peeled a few off for The Wharf. One subscription instead of three or four (charts and replay are on Pro).

## Hook (first words on screen, readable at 0.0 s)
"Sticky notes, don't be angry."

## On-screen script (seamless 7.73 s loop, 124.1 BPM, beat = 0.483 s, every change on the beat)
| Time | On screen | Audio |
|---|---|---|
| 0.0–3.2 s (pops at 7.49, settled by 0.0) | Dave bubble: "Sticky notes, don't be angry." Five sticky notes cover his monitor ("journal login", "charts login", "replay login", "backtest login", "prop rules"), each with grumpy brows | bubble boop (high) |
| 1.45–4.65 s | Yellow bubble from the notes: "…Why?" (all notes hop); clears just before the stare | boop (low) + grumpy "hmph" chorus (3 voices) |
| 2.9–7.5 s | Dave bubble: "Because it's one login now." Dave points at the monitor | boop |
| 4.83 s | No new text. Dave's deadpan cute stare (big sparkly eyes, blush, tiny "w" mouth), camera pushes in | groove drops to marimba only + sparkle "ting" |
| 5.32–6.35 s | Notes melt (blush, happy eyes, smiles), then droop and flutter off one per 32nd note (beats 11.5–12.0), revealing the monitor: plain The Wharf mark + "THE WHARF" wordmark (no trades, no numbers) with a soft mint glow | "aww" slide, paper flutter per note, soft chime on beat 12.5 (6.04 s) as the screen shows |
| 6.77 s | — | groove back |
| 7.0–7.37 s | The notes fly back and slap onto the screen one per 32nd note (slaps on beats 14.75–15.25, 7.13–7.37 s), grumpy again; stare and zoom ease back; punchline fades 7.38–7.53 as line 1 pops at 7.49 → frame 0 | paper slap ×5 |

Every on-screen line ≤5 words (hook 5, "…Why?" 1, punchline 5; note labels 2 each). Small "The Wharf" watermark bottom-left (x 82, baseline y 1500, 42% opacity) throughout. No end screen (it would break the loop); the name sits on Dave's monitor. No URL, price, "free plan", sign-up text, slogan, tool list or app screen with trades. Text inside the safe zone at all times (bubbles x 100–990 settled, y 262–636; with the pop overshoot the bubble shapes reach x 85–1046 and the text stays inside x 70–1010).

## Length
7.73 s (4 bars at 124.138 BPM = 232 frames).

## Audio
Original, made in code (`tools/sticky-notes-dont-be-angry/audio.py`, numpy/scipy, no samples/voice/existing melody): 124 BPM C major F–G–Em–Am (IV–V–iii–vi) synth-marimba arpeggio with toy-piano answers, Karplus-Strong pizzicato bass, soft kick, clap and 16th shaker, light pad; groove drops to marimba only for the cute stare (beats 10–14) and comes back for the loop. SFX: boop per bubble, grumpy hmph chorus on "Why?", sparkle ting on the stare, aww slide, paper flutter per falling note, soft marimba chime on the reveal, paper slap per note as they stick back. Mixed circularly (tails wrap) so the file loops: sample jump at the loop point 0.019 vs median step 0.008 (max in-file step 0.31), no click. **Measured integrated loudness: −17.1 LUFS** (ebur128 on the final mp4), LRA 0.9 LU, true peak −3.8 dBFS.

## Palette
Soft navy night #18223F → #2B3B66 wall, floor #26345C, desk #3B4F86, sticky-note yellow #FFE36E, mint #A8EBCF (notes, mug, screen glow), one pink note #FFC2CF, warm lamp glow #FFD98A, ink #1B2236, blush #FF8FA8, app screen #0B0F1A. Different from wallet (lilac/blush) and year-montage (warm polaroids).

## Today's test
**Every on-screen line ≤5 words** (wallet's punchline was 9 words). Measure IG 3s view rate and IG avg watch vs wallet-dont-be-angry (IG 173 / 4.84s on 8.0s / 45.7%; TT 893).

## Pitch
Told as the joke: separate tools = separate logins on sticky notes; the punchline "Because it's one login now." (new line, no "pay", no "only … one trading app"), and the reveal is just The Wharf's name/mark on his monitor. Pinned comment (ED, 4 Dec) closes on the exact PITCH.md line "One subscription instead of three or four." (not used in the last 14 days; "Journal, charts, replay, backtester and prop rules. One app." was used in the 29 Nov xmas-table pinned comment, so the creator's "…in one place" variant was a near-repeat and is gone), and says charts and replay are Pro. No prices, no subscription list, no paywall tiers, no claim that it replaces any product.

## Trend
TikTok "Teacher, don't be angry… because I'm so cute" ([Virlo](https://virlo.ai/trending-on-tiktok-this-week)); example [1.97M views, 29.8K saves](https://www.tiktok.com/@ouushi_ii/video/7711452867407760671). Structure and timing only; our own words, drawing and audio.

## Builds on
wallet-dont-be-angry (1 Dec TEST → Proven 3 Dec, TT 893 = ~1.9× median). Kept: three-line call and response, deadpan cute stare with sparkles + blush, the angry thing melts, ~8 s seamless loop with changes on the beat, flat 2D Dave, The Wharf only inside the story + small watermark, no end screen. Changed: the angry thing (login sticky notes on the monitor), angle (juggling tools/logins, not price), hook, punchline, payoff (notes flutter off → The Wharf screen → slap back on for the loop), palette (navy night desk + sticky yellow/mint), bed (brighter marimba/pizzicato at 124 BPM vs 120 BPM music box).

## Creator notes (C1, 4 Dec)
- Seam checked: frames 229–231 → 0–2 are one continuous pop of line 1 (same poses, notes grumpy and stuck, no empty-bubble frame); punchline fade overlaps line 1's pop.
- Line-1 / punchline pop overshoot (~10% for ~3 frames, scaled from the tail) pushes the bubble's left edge ~5 px past x 70 briefly; settled text is inside the safe zone. (Fixed by ED, see below.)
- During the fall, notes leave the monitor and briefly cross x 1010 / below y 1500 (graphics only, no lines of text there that matter).
- Monitor screen is drawn (The Wharf favicon mark from `site/favicon.svg` + wordmark), not a captured app screen: no trades, so no "Sample data shown" needed.
- **Pinned comment, round 2 (K2 fix):** dropped the tool list (repeated 1 Dec / 2 Dec and echoed 29 Nov) and changed the product-sentence shape (no colon list); "a few" so it doesn't claim to replace every product; short Pro note kept.

## Editor notes (ED, 4 Dec)
- **Pinned comment rewritten.** The creator's version opened "Tag the trader whose…", the same opening as 1 Dec wallet ("Tag the trader whose wallet…") and close to 29 Nov ("Tag the friend whose…"), and its pitch line was a near-copy of the 29 Nov line. Verified in POSTS.md / posts/2026-11-29/xmas-table.post.md: "Journal, charts, replay, backtester and prop rules. One app." was used 29 Nov (the brief's "last used 11 Nov" is wrong). New comment opens on a question about the video and closes on the exact, unused PITCH.md line "One subscription instead of three or four."; charts and replay are marked Pro; no price, link, "free plan" or claim of replacing a product. Lines used in the last 14 days avoided: "Stop paying for three trading subscriptions." (21 Nov), "Journal, charts… One app." (29 Nov), "Because I only pay for one trading app now." (1 Dec), "Your trading tools shouldn't cost more than your trading." (2 Dec).
- **Beat grid.** The note flutters (0.09 s apart) and the slap-back (0.05 s apart, logged as "one per sixteenth") were off the grid. Now both run one per 32nd note (B/8 = 0.060 s): flutters on beats 11.5–12.0, slaps on beats 14.75–15.25 (one lands on beat 15). The reveal chime moved from 6.01 s to beat 12.5 (6.04 s). The screen is now fully clear from ~6.35 s (was ~6.47 s), so the The Wharf reveal holds slightly longer before the notes fly back at beat 14.5.
- **Safe zone / frame edge.** The punchline bubble's pop overshoot (12%, scaled from the tail) pushed its right edge to ~1093 px, past the frame for ~3 frames, and the left edge to ~65 px. Bubbles are now x 100–840 (line 1) and x 100–960 (punchline): measured over all 232 frames the bubble shapes stay within x 85–1046 and all text within x 175–980, y 263–619 (watermark baseline y 1500).
- **Frame 0 changed** (bubble 20 px narrower), so the cover was re-exported from the new frame 0.
- **Kept as is (checked):** hook readable at frame 0; text changes on beats 15.5 / 3 / 6, stare on 10, groove back on 14; every on-screen line ≤5 words (hook 5, "…Why?" 1, punchline 5, labels 2, "THE WHARF" 2); note labels generic; no slogan, URL, price, sign-up text, feature list or end card; loop seam clean (frames 226–231 → 0 are one continuous pop of line 1; audio step at the loop 0.032 vs in-file median 0.007, no click); caption "My monitor has more sticky notes than screen 🫠" (new opening, matches the video) and TikTok title unchanged.
- **Final:** 7.73 s (232 frames, 30 fps, 1080x1920), integrated **−17.1 LUFS**, LRA 0.9 LU, true peak −3.8 dBFS (ebur128 on the final mp4).
