# 中軸毒舌百日練 Axis-Roaster 100

A roast-mode practice tracker for Latin dance stability, built in the style of [Mouth-Sealer 100](../mouth-sealer-100/). It targets five recurring faults: straight standing leg, pelvis/ribs/head stacking, full weight transfer, arms driven from the back, and a steady head with a spotting point.

## Features

- **今日課表 Rotation**: three 32-minute sets picked by weekday. A 下盤 runs Mon/Thu, B 中軸 runs Tue/Fri, C 上半身 runs Wed/Sat, and Sunday is video review. You can switch sets by hand.
- **Drill timer**: tap a drill to start a countdown. It shows roast and hype lines, beeps and vibrates at the end, and ticks the drill off automatically. **▶ 從第一個沒做的開練** chains every drill that is still undone.
- **達標 rule**: a day passes with ≥ 30 minutes done, or with a submitted Sunday video review. The tool tracks your streak and your total passing days.
- **五大罪狀 review**: rate each fault on your weekly video (3 慘不忍睹 → 0 已修正) and see the last 8 ratings as mini bars. A fault counts as **斬首** (fixed) after two reviews in a row at 0.
- **練習音樂 Practice music**: starting a drill (or **▶ 從第一個沒做的開練**) plays a random track. Add your own songs with **＋ 加入我的音樂**; they are kept in this browser's IndexedDB and never uploaded. With no songs added, it plays a random built-in Latin groove at 90% of WDSF competition tempo. The competition tempo is the midpoint of each WDSF range (Cha Cha 30–32, Samba 50–52, Rumba 25–27, Paso Doble 60–62, Jive 42–44 bars per minute), so practice runs at Cha Cha 112, Samba 92, Rumba 94, Paso Doble 110 and Jive 155 beats per minute. Your own songs also play at 90% speed with their pitch kept. The grooves: Cha Cha (cowbell, güiro, son clave, conga tumbao, anticipated bass, montuno stabs), Samba (surdo, ganzá, tamborim, agogô), Rumba (rumba clave, conga, bass, pad), Paso Doble (march snare, oom-pah bass, brass, crash every 8 bars) or Jive (swung ride, backbeat, walking bass). All music, your own songs included, plays through a gain boost and compressor so it is loud enough over a phone speaker. Every 8 beats (one dance phrase) count 1 gets a bell and crash, and with **拍點提示** on (default) every bar's beat 1 also gets a woodblock. A big 1–8 counter shows where you are (Samba adds the "a", Cha Cha the "4 &"). Cha Cha puts its strongest bell, kick, bass and chord on beat 1; Samba marks 1, a (the 3/4 + 1/4 split) and 2 clearly. Music pauses with the timer, **換一首 ⏭** skips, and it stops when you quit or finish the set. Auto-play can be turned off.
- **毒舌鏡子 Roast Mirror**: roasts your worst-rated fault that is still alive, gives the fix, then starts the matching drill from today's set.
- **罵度 Roast level**: 💀 魔鬼 (default), 🔥 地獄 or 🐍 毒舌, picked under the mirror button and stored in `localStorage` under `ax100_roast_level`. Each level has its own roast and skipped-day lines; 魔鬼 is the harshest.
- **語錄庫**: 魔鬼, 地獄 and 毒舌 roast lines (each paired with its fix), hype lines, and lines for skipped days.

The roasts target technique, not the dancer. Text uses the same sizes as Mouth-Sealer 100 (16px base), with a small icon on every set, drill, fault and card.

## Published App

**https://egg4lab.github.io/gitgiggle/gigglers/axis-roaster-100/**

## Several sets a day

You can practise A, B, C and the Sunday set on the same day. Switch tabs freely; each tab shows how many of its drills are done today (for example `2/6`, or `✓` when all are done), and the day's minutes add up across every set. The practice log lists the sets done that day (for example `A+B`).

## Data storage

Practice records are append-only and cannot be cleared:

- There is no clear or reset button.
- A ticked drill stays ticked. Trying to untick it gets a roast instead.
- A submitted video review is locked for that day.

Records are stored in `localStorage` under `ax100-data`, with a backup copy under `ax100-data-bak`. On load the two are merged, so losing one key loses nothing. Before every GitHub push the tool merges the copy in the repo first, so a new or emptied device can't overwrite older records.

## GitHub Sync

This uses the same pattern as Mouth-Sealer 100. Data syncs through `ax100-state.json` in this folder, and settings are stored under `ax100Github*` keys.

1. Create a GitHub PAT with `repo` scope, or a fine-grained token with Contents: Read and write.
2. Open **雲端同步 GitHub Sync**, paste the token, and click **儲存設定**.
3. Changes push automatically. **立即同步** merges right away.

Merging works per date. Reviews from the newer side win. For sessions on the same date, the longer one is kept.

The token stays in the browser's `localStorage` and is never committed.

One token covers both tools on this site: saving a token in either Axis-Roaster 100 or Mouth-Sealer 100 also saves it for the other.

## Use as a phone app

Open the published link in Safari or Chrome and choose **Add to Home Screen**.

---

*Part of the [GitGiggle](https://github.com/egg4lab/gitgiggle) repository.*
