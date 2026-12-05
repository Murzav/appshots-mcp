---
name: appshots-mcp
description: >
  Use this skill for ANY task involving App Store screenshots for iOS apps: generating,
  localizing, re-rendering or uploading screenshots, writing ASO keyword-aware captions,
  designing screenshot templates with device frames, capturing clean simulator screenshots,
  or fixing one screenshot/locale without re-rendering everything.
  Activate whenever the user mentions App Store screenshots, ASO, screenshot captions,
  fastlane deliver/frameit, device frames, or localized marketing images for an iOS app.
---

# appshots-mcp Skill

appshots-mcp is an MCP server that generates ASO-optimized App Store screenshots:
up to 780 final images per app (39 locales x 5-10 screenshots x 1-2 devices).
The AI logic (keyword analysis, caption writing, translation) is done by the agent;
the server provides tools, simulator capture, Typst rendering and validation.

## Trigger Conditions

### Generation
- "generate App Store screenshots / make screenshots for my app"
- "localize screenshots / screenshots in N languages"
- "update screenshots for the new release"
- "сделай скриншоты для App Store / локализуй скриншоты"

### Captions & ASO
- "write screenshot captions / marketing text for screenshots"
- "captions should use my ASO keywords / keyword coverage in screenshots"
- "translate screenshot captions"

### Design
- "design a screenshot template / add device frames / rounded device corners"
- "RTL / Arabic / Hebrew / CJK screenshots break"
- "change screenshot colors / fonts"

### Granular fixes
- "fix screenshot 3 / fix German text on screenshot 5"
- "re-capture the stats screen"

### Upload
- "upload screenshots to App Store Connect / fastlane deliver"

---

## Prerequisites

**If appshots-mcp tools are unavailable**, tell the user:
```
appshots-mcp is not configured. Install and add to Claude Code:

  brew install Murzav/tap/appshots-mcp      # or: cargo install appshots-mcp
  claude mcp add appshots-mcp -- appshots-mcp --project-dir /path/to/your/app
```

Requirements: macOS with Xcode + iOS Simulator for capture; fastlane metadata in
`fastlane/metadata/{locale}/` (keywords.txt, name.txt, subtitle.txt) for ASO analysis.

**Step 0 — Always run first:**
```
get_project_status({})   // config, templates, captions, captures readiness
```

---

## Key Rules

- **OKLCH only**: all colors are `oklch(L%, C, Hdeg)`. Never use hex, RGB or HSL.
- **Captions reinforce ASO keywords** — never random marketing text. Run `analyze_keywords` first.
- **Template resolution**: `templates/template-{mode}.typ` → `templates/template.typ` → `template.typ`.
- **Locale fallback**: es-MX→es-ES, fr-CA→fr-FR, en-AU/CA/GB→en-US, pt-PT→pt-BR, zh-Hant→zh-Hans.
- **Required sizes**: iPhone 6.9" (1320x2868), iPad 13" (2064x2752). Max 10 per locale.
- **Granular regeneration**: every rendering tool accepts optional `modes` and `locales`. Never re-render all 780 images to fix one.
- Never edit `appshots.json` by hand — use `plan_screens`, `save_captions`, `save_template`.

---

## How Screenshot Modes Work

Each app screen gets a numeric mode (1-10). The app's `ScreenshotMode` Swift enum maps modes to UI states:

1. The app is launched with `xcrun simctl launch --screenshot-N <udid> <bundle_id>`.
2. `ScreenshotDataProvider` checks `ProcessInfo.processInfo.arguments` for `--screenshot-N` and loads mock data.
3. Complex state (streaks, pro status) is written with `seed_defaults` before launch.
4. `capture_screenshots` captures a clean framebuffer image per mode (no bezels).
5. `compose_screenshots` renders the final PNG via Typst with captions and optional device frame.

If the app has no `ScreenshotMode` yet, use the built-in prompt `prepare-app`.

---

## Workflows

### Full pipeline (first time)

Use built-in prompt `generate-screenshots`, or manually:
```
scan_project({})                         // parse fastlane/metadata for all 39 locales
→ analyze_keywords({"locale":"en-US"})   // keyword coverage gaps
→ plan_screens({...})                    // mode -> keyword -> messaging
→ save_captions({"locale":"en-US", ...})
→ translate captions for remaining locales (one subagent per locale), save_captions each
→ review_captions({}) / get_caption_coverage({})
→ validate_layout({})
→ list_simulators({}) → warm_simulator({...}) → seed_defaults({...})
→ capture_screenshots({})
→ compose_screenshots({})                // parallel, 4 concurrent by default
→ run_deliver({})                        // only after the user confirms upload
```

### Design a template

Use built-in prompt `design-template`, or:
```
get_template({}) → save_template({...}) → preview_design({...}) → validate_layout({})
```
Use `suggest_font` for non-Latin scripts. Custom fonts go to `appshots/fonts/`.
Device frame options: raw capture, rounded card (`rect(radius: ..., clip: true)`),
or a transparent PNG bezel overlay.

### Fix one screenshot

```
"Fix screenshot 3"            → compose_screenshots({"modes":[3]})
"Fix German text on #5"       → save_captions(de-DE) → compose_screenshots({"modes":[5],"locales":["de-DE"]})
"Re-capture stats screen"     → capture_screenshots({"modes":[4]}) → compose_screenshots({"modes":[4]})
```

### Scroll or tap before capture

```
interact_simulator({...})  // scroll/tap via CGEvent, then capture_screenshots
```

---

## Glossary

`get_glossary` / `update_glossary` share `glossary.json` with **xcstrings-mcp**, so
in-app strings and screenshot captions use the same terminology.

---

## Tool Quick Reference

| Tool | Purpose |
|---|---|
| `get_project_status` | **Always first** — readiness check |
| `list_simulators` | Available simulators (UDID, runtime, state) |
| `warm_simulator` | Pre-boot, grant permissions, 9:41 status bar |
| `seed_defaults` | Seed UserDefaults via plist import |
| `interact_simulator` | Scroll or tap in the simulator |
| `capture_screenshots` | Clean framebuffer captures |
| `scan_project` | Parse fastlane metadata for 39 locales |
| `analyze_keywords` | Keyword coverage gaps for a locale |
| `plan_screens` / `get_plans` | Mode → keyword → messaging plan |
| `save_captions` / `get_captions` | Captions per locale/mode |
| `get_locale_keywords` | Read keywords.txt for a locale |
| `get_caption_coverage` | Locale x mode matrix |
| `review_captions` | Keyword coverage per caption |
| `save_template` / `get_template` | Typst templates |
| `preview_design` | Render one preview |
| `validate_layout` | Check templates for errors |
| `suggest_font` | System font for a locale's script |
| `compose_screenshots` | Render final PNGs |
| `run_deliver` | Upload via fastlane deliver |
| `get_glossary` / `update_glossary` | Shared terminology |

## Prompts

| Prompt | Purpose |
|---|---|
| `prepare-app` | Create ScreenshotMode enum + ScreenshotDataProvider in Swift |
| `design-template` | Typst template with OKLCH, auto-scaling text, RTL |
| `generate-screenshots` | Full 10-step pipeline from scan to deliver |

Source & docs: https://github.com/Murzav/appshots-mcp (MIT / Apache-2.0)
