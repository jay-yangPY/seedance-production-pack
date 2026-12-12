# Seedance Production Pack

**[English](README.md) | [中文](README_zh.md)**

Turn an idea or a whole script into a **Seedance 2.5 production pack**: which images to make (with a prompt for each), which 30-second clips to run (with a copy-ready prompt and the upload order for each), what to test first, and what to leave for the edit.

Most Seedance skills help you write *one* good prompt. This one is for the hard part: **dozens of clips where faces don't swap, rooms don't jump, the light doesn't flicker, the pacing doesn't drag, and nothing gets blocked** — so no clip is wasted money. Every rule here comes from hundreds of real 30-second generations and several finished short dramas.

<table>
<tr>
<td><a href="examples/01_城市沙盘/"><img src="docs/img/demo_沙盘.gif" width="420"></a><br><sub>Miniature city · text only · 7 locations in 30 s</sub></td>
<td><a href="examples/05_三出镇海戏_撞火变身/"><img src="docs/img/demo_镇海戏.gif" width="420"></a><br><sub>Folk fantasy · 8 reference images · Southern Min (Hokkien) dialogue</sub></td>
</tr>
<tr>
<td><a href="examples/07_画个办法_画室出发/"><img src="docs/img/demo_画个办法.gif" width="420"></a><br><sub>Kids' 3D animation · 4 characters, 10 images, no mix-ups</sub></td>
<td><a href="examples/06_自己人系统_开头/"><img src="docs/img/demo_自己人系统.gif" width="200"></a><br><sub>Vertical comedy · Mandarin + Teochew</sub></td>
</tr>
</table>

Every clip above is a single raw 30-second generation — no editing. Prompts and reference images for each are in [`examples/`](examples/).

## Run one clip in 10 minutes (start here)

Skip the rules for now and get one 30-second clip first:

1. **Open any AI** (DeepSeek, ChatGPT, Claude, Doubao), upload [`for-any-ai/规则合一_上传给AI.md`](for-any-ai/规则合一_上传给AI.md) and send (swap in your own idea):

   > Using these rules, make a production pack for one 30-second clip. Idea: a convenience store on a rainy night; the clerk catches an orange cat stealing oden. Vertical 9:16. Skip the script and review steps and give me two things: (1) the 2–4 images to make, each with an image prompt; (2) one 30-second prompt ready to paste into Seedance 2.5, with the upload order of the images.

2. **Images**: paste each image prompt into Doubao / Jimeng (or any image model) and save them with the names it gives.

3. **Video**: in Doubao's 视频生成 (video generation) panel, pick **Seedance 2.5**, upload the images in order, paste the prompt, generate. Pick the model in that panel — typing "generate a video" in the chat uses an older model.

Once that works, use the full workflow below for longer pieces.

## What you get

Give it an idea or a script. It hands back five things, every time:

1. **Image list + image prompts** — character sheets (face + full body), scene plates (main, reverse angle, top-down, lighting variants), props. One prompt per image, file name on top.
2. **Clip list + video prompts** — one copy-ready prompt per 30-second clip, plus the upload order (image 1, image 2 …).
3. **What to test first** — the 1–2 clips most likely to break, and what to check when they come back.
4. **Edit list** — what not to ask the model for (on-screen text, phone screens, freeze frames, glows, transitions) and how to do it in the edit.
5. **Self-check** — run against the pitfall list and `check_prompt.py`.

## Two ways to use it

**A. Idea → pack** (30–90 s: an ad, a gag, a short scene)
Beat sheet by the second → images needed → video prompts → test → edit list.

**B. Script → pack** (long scripts, multi-episode short dramas, short films)
Seven steps, each with a gate you must pass before moving on:

| Step | What | Gate |
|---|---|---|
| 0 Setup | aspect ratio, length, clips per episode, style, dialect, budget | approved |
| 1 Script | outline → beat cards → shot script → timing ledger → self-review + blind review | blind score ≥ 7/10 |
| 2 Script → assets | entity list → character/scene/prop cards → image prompts | list approved |
| 3 Polish assets | check every image, fix one thing at a time, add lighting/blocking/costume variants | every entity has a final image |
| 4 Production pack | master sheet (character lines, scene lines, light lines, costume calendar, clip table) → every prompt | auto-check passes |
| 5 Test 1–2 clips | full review of the riskiest clips | "looks good" |
| 6 Full pack | write all clips the tested way, consistency check, missing-image list | zero missing |

## Highlights

- **Density, not camera jargon.** 10–14 shots and 70–90 characters of dialogue per 30 s; something new every 2 seconds; one global line that stops the model from slow-motioning everything.
- **Consistency across clips.** Character, scene and light sentences are copied word for word into every clip; scenes get a main plate, a reverse angle and a top-down plate so rooms stop changing.
- **Test before you batch.** Run the 1–2 riskiest clips, fix the cause, fix every unrun clip with the same problem, then batch.
- **Dialect dialogue (rare).** Characters can speak **Hokkien (Minnan), Teochew, Cantonese** straight out of Seedance — no dubbing. Includes word tables, a verification routine and the first-line template. See `references/fangyan.md`.
- **Learn from reference films.** A script that cuts any video into shots, measures shot lengths and builds a contact sheet, plus a checklist for what to steal (hook, rhythm, sound, AI seams).
- **Works with any AI.** A Claude skill, plus an all-in-one rules file and step-by-step prompts for DeepSeek, Doubao, Kimi or ChatGPT.
- **Pitfalls from real money spent.** Words that make the model do the opposite ("not glowing" glows), what gets blocked at generation and at platform review, how to save credits.

## Install

**Claude Code**

```bash
git clone https://github.com/jay-yangPY/seedance-production-pack.git
cp -r seedance-production-pack/skills/seedance-production-pack ~/.claude/skills/
```

Then describe your idea or paste your script. The skill loads on its own, or ask for it by name.

**Claude.ai** — zip the `skills/seedance-production-pack` folder and upload it as a custom skill (if your plan supports custom skills).

**Any other AI (DeepSeek, Doubao, Kimi, ChatGPT …)** — upload `for-any-ai/规则合一_上传给AI.md`, then follow `for-any-ai/每一步复制用的提示词.txt` step by step. Practice first with `for-any-ai/测试剧本_修灯笼.md` (a 60-second script with a night scene, a big prop and three people).

## Tools we use

Seedance 2.5 for video (in mainland China we run it inside Doubao / Jimeng; abroad use any platform that offers Seedance 2.5), GPT or Doubao for images, DeepSeek or Claude for writing, CapCut / Jianying for editing. The same writing rules also work for multi-reference models such as HappyWan.

Rules are written in Chinese; Seedance reads Chinese prompts natively. English prompts work too — ask the AI to write the pack in English.

## Repo layout

```
skills/seedance-production-pack/
  SKILL.md                 the workflow
  references/xiefa.md      how to write Seedance 2.5 prompts
  references/muban.md      templates (script, cards, image prompts, master sheet, pack)
  references/bikeng.md     pitfalls and review red lines
  references/fangyan.md    dialect dialogue
  references/cankao.md     reference films and video references
  references/yangban_duihua.txt   a dialogue-scene prompt that passes every check
  scripts/check_prompt.py  prompt checker
  scripts/peitu.py         copies upload images into each clip folder, lists missing ones
  scripts/chaipian.py      cuts a reference video into shots + contact sheet
for-any-ai/                rules file + step prompts + practice script
examples/                  our own clips with their prompts
docs/                      full tutorial (Chinese)
```

## Examples

See [`examples/`](examples/). All examples are our own originals.

## License

[CC BY-NC 4.0](LICENSE) — free to use, share and adapt with credit; **not for commercial resale** (don't repackage it as a paid course).

## Author

Yang Onchain · [@YangOnchain](https://x.com/YangOnchain) on X — follow for new tests and updates. Models change every month; issues and PRs with your own test results are welcome.
