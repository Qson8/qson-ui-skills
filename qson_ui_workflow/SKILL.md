# qson-ui-workflow - AI 做 UI 工作流

## 使用

- Invoke this skill before generating a UI with AI, when a generated page looks template like, or when the user mentions qson_ui_workflow or asks how to brief an AI for design.

- This is the method skill of the qson-ui-skills family. The effect skills hold what to build, and this skill holds how to get an AI to build it well.

- Read [the workflow reference](references/workflow.md) for the full method and [the checklist](references/checklist.md) before and after generation.

- For the Codex executor toolkit, read [the Codex toolkit reference](references/codex-toolkit.md): six capability packs (Computer Use, Caveman, Playwright, Superpowers, office trio, hollandcut), the clarify-before-coding flow, isolated trial installs, and the restart-and-self-report verification.


## 工作流七步（第2/16/18集）

- Prepare the skills first, then clarify what the page must do, then align effect terminology, then set the aesthetics, then motion, then code with restraint, then automated testing and fixing, in that order and without skipping.

- The division of labor never changes: one role clarifies what to do, one role decides how it should look, one role names effects precisely, and the executor only executes.

## 去模板感规则（第1/2/16/18集）

- Anchor one strong aesthetic direction before generating and never let the AI average freely; give it rules it cannot cross rather than vague direction advice.

- Load a brand token set when one exists so the AI has a stance, and treat the known AI defaults, purple gradients, centered layouts and generic fonts, as a reverse checklist to remove.

- Translate vague wishes into named effects with implementation notes before any coding, land every effect in concrete details, and run an aesthetic before and after comparison instead of retrying prompts blindly.

## 术语对齐（第16集）

- When a wish cannot be named, name it first: identify the effect name and its implementation approach, then hand the named effect to the executor together with the design rules.

- Read [the workflow reference](references/workflow.md) for terminology examples and the recommended skill inventory with episode sources.

## 外部设计 skill 分工（2026-11-22 接入）

- 新页面/改版的分工：先走 `frontend-design` 定审美方向（token、排版、版式），再走 `impeccable` 当设计总监（shape/craft/new-work，critique/audit 评审）；动效与交互要落成名时用 qson_ui 家族点名；终审一律用 qson_ui_principles 评审标准 10 条 80 分。
- 与 qson-ui 无硬冲突，裁决四条：① 标题上不加眉题小标签（Impeccable 的 ban，brief 也推不翻）；② 不默认卡片网格铺页面；③ 玻璃只作特定效果、不纯装饰（与 qson_ui_glass 真折射规矩一致）；④ 动效只留一个主导时刻。
- `impeccable` 只装了文本：launcher、截图、hooks 未装，Setup 走它自带的 launcher 不可用 fallback（先单独报一句、直接读项目现有的 PRODUCT.md/DESIGN.md）；要开 launcher/hooks 须 Qson 另行决定。
