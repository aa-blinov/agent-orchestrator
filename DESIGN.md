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
Don't:
- Don't добавляй декоративные ANSI-цвета или индикаторы в стандартный вывод MCP.
- Don't называй рабочую копию границей безопасности.
Do:
- Do указывай агента и код завершения.
- Do оставляй стандартный вывод протоколу, диагностику передавай в ответах инструментов.
Full: .impeccable/design-full.md (read a section when you need its detail)
