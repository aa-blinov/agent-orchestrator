---
name: Agent Orchestrator
description: Локальный терминальный мост между ведущей программой и кодовыми агентами.
colors:
  primary: "#2b3a55"
  neutral-bg: "#faf7f2"
typography:
  body:
    fontFamily: "system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  title:
    fontFamily: "system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
rounded:
  md: "8px"
spacing:
  sm: "8px"
  md: "16px"
---

# Design system: Agent Orchestrator

<!-- impeccable:design-map -->
Name: Agent Orchestrator
Colors: primary #2b3a55, neutral-bg #faf7f2
Fonts: system-ui (body, title)
Spacing: sm 8px, md 16px
Radius: md 8px
## Components
- Terminal MCP: единственные элементы интерфейса — текстовые разделы с названием агента и кодом завершения, названием режима, результатом, путём и веткой рабочей копии, изменёнными файлами, сводкой, diff и ответом агента.
- Top navigation: brand и ссылки; brand — weight 700, цвет #2b3a55, letter-spacing -0.01em; ссылки 15px, hover — underline и цвет #223148; полоса — border-bottom 1px solid #d3dae2.
- Language switch EN/RU: inline-flex, border 1px solid #2b3a55, radius 999px, overflow hidden; ссылки padding 2px 12px, 14px; [aria-current="page"] — фон #2b3a55, текст #faf7f2.
- Buttons primary/secondary: padding 10px 20px, radius 8px, border 1px solid #2b3a55, weight 600; primary — фон #2b3a55, текст #faf7f2, hover фон #223148; secondary — прозрачный фон, текст #2b3a55, hover фон #fffdf9 и текст #223148; focus-visible — outline 2px solid #2b3a55, outline-offset 3px, radius 2px.
- Mechanism strip: flex, gap 26px; пункты — фон #fffdf9, полные границы 1px solid #2b3a55, radius 8px, padding 12px 14px, 15px/1.4, weight 600; стрелки — CSS ::after «→», цвет #46586c (на ≤760px — колонка и стрелка «↓»).
- Terminal pre: фон primary #2b3a55, текст neutral-bg #faf7f2, radius 8px, padding 16px 20px, white-space pre-wrap, overflow-wrap anywhere, 13.5px/1.55.
- Inline code: ui-monospace, "Cascadia Mono", Consolas, monospace, 0.92em; фон #fffdf9, border 1px solid #d3dae2, radius 4px, padding 1px 6px.
Don't:
- Don't добавляй декоративные ANSI-цвета или индикаторы в стандартный вывод MCP.
- Don't называй рабочую копию границей безопасности.
Do:
- Do указывай агента и код завершения.
- Do оставляй стандартный вывод протоколу, диагностику передавай в ответах инструментов.
Full: .impeccable/design-full.md (read a section when you need its detail)
