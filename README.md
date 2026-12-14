# keyframe-first-frame — Lock the Pose, Let the Model Animate

> If the motion won't land, freeze it in a photo first.

An agent skill for AI video generation. When a text-to-video or image-to-video model keeps missing the intended action, stop re-rolling prompts. Break the motion into keyframe stills, lock each pose in an image, and let the video model handle only the transition between frames.

**Core idea: poses belong to images; text only describes the transition.**

## Why

Pose descriptions in text are inherently ambiguous — "turn and look back" means something different to every model. Common failures: wrong turn angle, wrong hand gesture, smeared jump poses, drifting dance moves. A still image pins the pose down exactly.

## When to use it

- The same action has failed 2+ generations
- The action has a clear peak pose: jump apex, turn-and-look-back, heart gesture, sword swing, dance freeze
- You want to reproduce a specific move from a reference video
- Multi-segment long videos where segment seams don't match

Skip it for simple motions models already handle well (walking, blinking, smiling) — generate those directly.

## How it works

1. **Split into keyframes** — start / peak / end (three frames; five for complex moves). The peak frame matters most.
2. **Make the keyframe images** — frames extracted from a reference video (most accurate) > generated freeze-frame stills > user-supplied photos.
3. **Animate from the first frame** — use the start frame as the first frame; the prompt describes only the transition. With first+last-frame models, pass start + peak and animate half the motion per segment.
4. **Stitch segments** — join segments on the same shared keyframe image with FFmpeg; redo only the segment that fails.

## Quick start

Drop this folder into your agent's skills directory (e.g. Muse: `~/workspace/custom-skills/`), and the agent follows the workflow in [SKILL.md](SKILL.md). Or paste `SKILL.md` into any AI assistant as an operating manual.

Full workflow, prompt templates, and failure checklist: [SKILL.md](SKILL.md). Worked example: [examples/转身回眸.md](examples/转身回眸.md).

## Maintainer

Maintained by Rick Chen ([@cytliu](https://github.com/cytliu)). Proposed by a community member on 2026-12-11 and built into a reusable skill the same day; also listed on Agensi.io.

## License

MIT — see [LICENSE](LICENSE).

---

# 关键帧首帧锁动作（keyframe-first-frame）

> 动作不到位，就给照片定格。

一个给 AI Agent（Muse 等）用的技能：生成视频达不到预期动作时，不反复改提示词碰运气，而是把动作拆成关键帧照片，先定格姿势，再让视频模型只负责帧与帧之间的过渡。

## 为什么需要它

文生/图生视频最常见的翻车：转身角度不对、手势错、跳跃姿势糊、舞蹈动作飘。文字描述姿势天生模糊——"转身回眸"一千个模型一千种转法。但一张照片能把姿势钉死。

核心分工：**姿势交给图，文字只管过渡。**

## 什么时候用

- 同一动作生成 2 次以上仍不到位
- 动作有明确峰值姿势：跳跃最高点、转身回眸、抬手比心、挥剑、舞蹈定格
- 要复刻参考视频的某个动作
- 长视频多段拼接，衔接处动作对不上

不用：简单走路、眨眼微笑等模型擅长的小动作，直接生成即可。

## 用法

把本目录放进你的技能目录（如 Muse 的 `~/workspace/custom-skills/`），Agent 会按 `SKILL.md` 的流程执行。也可以直接把 `SKILL.md` 的内容贴给任何 AI 助手当操作手册。

流程四步：

1. **拆关键帧**：起势 / 峰值 / 收势三帧，复杂动作拆五帧。峰值帧最重要。
2. **做关键帧图**：参考视频抽帧（最准）> 生成定格图 > 用户给的照片。
3. **首帧图生视频**：起势帧作首帧，提示词只写过渡过程；支持首尾帧的模型用起势+峰值，一段半个动作最稳。
4. **多段拼接**：段间用同一张关键帧图衔接，FFmpeg 拼接，哪段不行只重做哪段。

详细流程、提示词模板和踩坑清单见 [SKILL.md](SKILL.md)，完整走一遍的例子见 [examples/转身回眸.md](examples/转身回眸.md)。

## 配套技能

- 锁脸：人物视频先保证脸一致（首帧法：脸交给图），再用本技能锁动作。
- 具体模型的提示词格式按各模型自己的规范走，本技能只管关键帧拆法。

## 来源

2026-12-11 由群友「有幸亦有情」提议——"生成视频做不到预期动作的时候就提供关键帧照片"，Rick 确认落地成技能。

## License

MIT，见 [LICENSE](LICENSE)。
