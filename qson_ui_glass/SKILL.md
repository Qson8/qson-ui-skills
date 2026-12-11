# qson-ui-glass - 液态玻璃（真折射）

## 使用

- Invoke this skill when the user wants liquid glass, iOS 26 style glassmorphism with real refraction, glass tab bars, toggles, sliders, cards or select capsules, or mentions qson_ui_glass.

- This is a standalone skill in the qson-ui-skills family. The family index is the `qson_ui` skill.

- Read [the glass effects reference](references/glass-effects.md) for the named patterns and [the implementation reference](references/implementation.md) before generating liquid glass UI. Use [the prompts file](references/prompts.md) when briefing an AI executor.

## 原生路线 Native Route（iOS 26 系统 Liquid Glass，2026-12-11 补收）

- Route split: on native iOS 26, use the system material first — do not hand-roll the WebGL shader. The shader route in this skill is the Web / Flutter fallback, not the native route.
- Layer ban [HIG Materials, 2025-09-09; 规范 §6]: Liquid Glass belongs on the functional layer only — tab bar, toolbar, sidebar, navigation bar, sheet, floating action button. Never on the content layer — list, card, image container, full-page background, scrolling content. GlassCard below is therefore Web / showcase only: on native iOS, never put glass on a card's content layer; if a card needs a glass feel, use a system floating control instead.
- SwiftUI API: `.glassEffect()` (regular capsule by default); group multiple glass pieces with `GlassEffectContainer(spacing:)` (ungrouped glass cannot sample each other); `.glassEffectID` for morphing; `.interactive()` for interactive glass. Standard system components pick up glass automatically on rebuild — do not re-implement them.
- regular vs clear: default to regular (adaptive, clearest; text-heavy components use regular only). Use clear only over photos / video (floating controls on an immersive card, video playback controls); on a light background add a 35% opaque black scrim, on a dark background or with AVKit standard playback controls (which carry their own scrim) add none. Never mix regular and clear, never stack glass on glass, tint only the primary action.
- Budget: custom glass only for the 1–2 most important functional elements per screen; at most 5 glass shapes per screen; glass never carries a drop shadow.
- Compatibility key `UIDesignRequiresCompatibility` (Info.plist) is a temporary bridge only. Per Apple documentation, the key is ignored once you build with the 27 SDKs (corroborated by multiple secondary sources citing Apple docs; HIG text not compared verbatim). Do not plan around it.
- Flutter: no system Liquid Glass — approximate with frosted glass (BackdropFilter blur) under the same layer ban, functional layer only, 1–2 elements. This route is unverified in this library; verify frame rate on a sample first (see implementation.md).

## 液态玻璃与毛玻璃的分界

- Liquid glass is not frosted glass. Frosted glass (CSS backdrop-filter blur) only blurs what is behind; liquid glass bends it: refraction grows toward the edges like a convex lens, the rim splits background colour into a red-blue chromatic fringe, and a 1–2px white edge line closes the shape. If a build only blurs, it is not this skill.

- The shape is an SDF rounded rectangle. Sampling offset follows the SDF gradient scaled by a falloff curve, so the centre stays almost still and the edge band bends. Internal blur stays near 1px; above 3px it collapses back into frosted glass.

- No drop shadow, ever. Shadow makes liquid glass look dirty; the white edge and rim light do the separation work.

## 四个控件（源包实测形态）

- Glass tab bar: the indicator is a second glass layer over the bar; dragged, it stretches along its velocity and squashes across it, then springs back with overshoot.

- Glass toggle: at rest the knob is white frost; pressed, it turns into a clear glass bead and grows, with different spring damping on the two axes so it lands jelly-like.

- Glass slider: while dragging, the knob scales up and becomes a magnifier, sampling the background scaled toward its centre.

- Glass card: a draggable glass plate; wherever it moves, the background under it bends. Glass only reads on a background with content. (Web / showcase only — see the layer ban in Native Route above; never on the native iOS content layer.)

## 补收：玻璃选中胶囊（短耳兔AI，2026-11-20）

- Glass select capsule: the current menu item sits on a frosted-glass capsule; tapping another item glides the capsule to it and lets it rebound gently on arrival. Click-driven, not drag-driven like the tab bar indicator; the glide spring reuses the tab bar's k 300 / ζ 0.5 as a library recommendation (the video states no timing). See the effects reference.

## 纪律

- At most 5 glass shapes on one screen and multiply every pixel parameter by min(devicePixelRatio, 2); a full-screen shader runs every frame.

- Real text and icons are DOM (or native views) aligned over the canvas, never baked into the background texture.

- Adapted from the open-source LiquidGlass-Pack v2.0 by 画心人 (MIT License); see the effects reference for provenance. Parameter values in the references are the pack's stated values, not recommendations invented here.

## 玻璃与沉浸式背景下的对比度（2026-12-11 补收，指针，不复制全文）

- 玻璃与沉浸式背景下的对比度处理主场在 qson_ui_principles 对比度章与《App 页面设计规范（全维度）v1.0》§12。
- HIG 给 clear 玻璃的 35% 遮罩只保证玻璃上的控制可读，不保证正文 4.5:1；正文压在照片／视频上，罩须 ≥ 55%（推荐 60%），35% 罩在亮部只有 2.43:1。
- 玻璃只上功能层，内容层不用玻璃；沉浸式档必须配罩，淡化档也要罩完再测一遍比值。
