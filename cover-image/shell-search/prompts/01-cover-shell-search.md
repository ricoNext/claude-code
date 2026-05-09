---
type: cover
palette: cool
rendering: flat-vector
---

# Content Context
Article title: Shell 执行与代码搜索
Content summary: 本章讲解 Agent CLI 工具系统中的三类高频工具：bash（执行任意 shell 命令）、glob（按文件名模式快速匹配文件）、grep（在文件内容中搜索正则表达式）。核心主题是工具分工协作：bash 负责"执行"语义，glob/grep 负责"只读搜索"语义，三者共享统一的工具调度链路，无需修改控制流。
Keywords: bash, glob, grep, 代码搜索, 工具系统, 终端, 文件查找, 正则搜索, Agent CLI, 工具分工

# Visual Design
Cover theme: 三工具协作搜索
Type: conceptual
Palette: cool
Rendering: flat-vector
Font: clean
Text level: title-only
Mood: balanced
Aspect ratio: 2.35:1
Language: zh

# Text Elements
Title: Shell 执行与代码搜索

# Mood Application
Use medium contrast, normal saturation, balanced visual weight.

# Font Application
Use clean geometric sans-serif typography. Modern, minimal letterforms. Chinese characters rendered in matching geometric sans-serif weight.

# Composition

Type composition:
- Conceptual type: Abstract shapes representing three tools working together, clean information hierarchy, distinct visual zones for each tool concept. Left zone ~60% for main illustration, right zone ~40% for title.

Visual composition:
- Main visual: Three flat-vector icons arranged in a triangular or horizontal cluster in the center-left area. Each icon represents one tool:
  1. Terminal/bash icon — a minimalist command-line window outline with a ">" prompt symbol and a blinking cursor bar, in bright cyan (#00BCD4)
  2. Glob/file-search icon — a folder outline with a grid of small file dots inside and a magnifying glass overlay, in steel blue (#4A90D9)  
  3. Grep/content-search icon — a document outline with three horizontal lines (representing text lines) and a small highlighted/colored line in the middle to represent a regex match, in indigo (#5C6BC0)
- The three icons are connected by thin, clean directional arrows or a subtle flow line showing they all feed into a central "tool registry" node — a small hexagonal or circular badge labeled with a subtle "TOOLS" mark
- Layout: icons arranged left-center, with generous whitespace on the right side for title placement
- Background: deep navy-to-dark-slate gradient (#0D1B2A to #1A2744), cool and technical
- Decorative: subtle dot-grid or fine crosshatch pattern in background, very low opacity; thin horizontal accent line separating icon zone from title zone

Color scheme:
- Background: deep navy #0D1B2A
- Primary accent: bright cyan #00E5FF (bash tool, glow effect)
- Secondary accent: steel blue #4A90D9 (glob tool)
- Tertiary accent: soft indigo #7986CB (grep tool)
- Title text: pure white #FFFFFF
- Decorative lines: #1E3050 (barely visible on background)

Color constraint: Color values (#hex) and color names are rendering guidance only — do NOT display color names, hex codes, or palette labels as visible text in the image.

Rendering notes: Flat-vector style — clean geometric outlines with no gradients inside shapes (except the background gradient is allowed). Uniform line weight for icon outlines (~2-3px equivalent). Shapes are simple polygons and rounded rectangles. No shadows, no textures on icons. Icons have subtle filled backgrounds (semi-transparent dark rectangles) to give them card-like presence.

Type notes: Conceptual layout — the three icons are the "concept visualization" of the three tools working together. Clear spatial separation between illustration zone and typography zone. No decorative text beyond the main title.

Palette notes: Cool palette — engineering blue, navy, cyan. The overall feel is dark-mode terminal aesthetic: professional, technical, slightly glowing.

# Title Placement
- Title text "Shell 执行与代码搜索" placed in the right 35-40% of the image
- Right-aligned or left-aligned within that zone, vertically centered
- Font: clean geometric sans-serif, bold weight
- Size: large, commanding, approximately 1/8 of image height per line
- Color: white #FFFFFF
- Optionally add a thin cyan accent line (#00E5FF, 2px) above the title as a decorative separator
- Subtitle line (smaller, muted): "第 11 章 · 工具系统" in lighter weight (#8FA8C8), positioned just below the main title
