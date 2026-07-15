# Anti-Slop Design

[Русский](#русский) · [English](#english)

## Русский

`anti-slop-design` — общий skill для OpenAI Codex и Claude Code, помогающий создавать и ревьюить интерфейсы без шаблонной AI-эстетики.

Skill заставляет оценивать не только отдельные цвета, карточки или эффекты, но и концепцию целиком:

- связь дизайна с реальным продуктом и аудиторией;
- самостоятельную композицию вместо готового SaaS-шаблона;
- единую типографику, палитру, геометрию и motion-систему;
- настоящий контент и работающие controls;
- контраст, clipping, focus, reduced motion и responsive-поведение;
- финальную проверку интерфейса в браузере.

Подробный русскоязычный стандарт находится в `references/slop.md`. Он был специально отредактирован для этого skill: повторяющиеся правила объединены, сторонние сайты, рекламные рекомендации, команды установки и истории чужих проектов удалены.

### Установка в Codex

```bash
git clone https://github.com/redactdeveloper/anti-slop-design.git ~/.codex/skills/anti-slop-design
```

### Установка в Claude Code

```bash
git clone https://github.com/redactdeveloper/anti-slop-design.git ~/.claude/skills/anti-slop-design
```

Если skill уже установлен для Codex, второй clone не нужен:

```bash
ln -s ~/.codex/skills/anti-slop-design ~/.claude/skills/anti-slop-design
```

Откройте новую сессию или перезагрузите skills, затем вызовите:

```text
Codex:       $anti-slop-design Спроектируй или проверь этот интерфейс...
Claude Code: /anti-slop-design Спроектируй или проверь этот интерфейс...
```

### Содержимое

- `SKILL.md` — workflow skill
- `references/slop.md` — полный русский anti-slop стандарт
- `agents/openai.yaml` — UI-метаданные Codex; Claude Code использует общий `SKILL.md`

### Автор

Skill и русская редакция созданы и сопровождаются [redactdeveloper](https://github.com/redactdeveloper).

### Лицензия

Mozilla Public License 2.0 (`MPL-2.0`). Изменённые MPL-файлы при распространении остаются под MPL-2.0, но skill можно объединять с файлами под другими, включая закрытые, лицензиями. Полный текст находится в `LICENSE`.

---

## English

`anti-slop-design` is a shared OpenAI Codex and Claude Code skill for designing and reviewing interfaces without generic AI aesthetics.

The skill reviews the complete design concept rather than isolated colors, cards, or effects:

- a clear relationship to the real product and audience;
- original composition instead of a stock SaaS layout;
- cohesive typography, palette, geometry, and motion;
- real content and functional controls;
- contrast, clipping, focus, reduced motion, and responsive behavior;
- final verification in a real browser.

The detailed Russian-language framework is stored in `references/slop.md`. It was editorially rewritten for this skill: duplicate rules were consolidated, while third-party sites, promotional recommendations, installation commands, and external project stories were removed.

### Install for Codex

```bash
git clone https://github.com/redactdeveloper/anti-slop-design.git ~/.codex/skills/anti-slop-design
```

### Install for Claude Code

```bash
git clone https://github.com/redactdeveloper/anti-slop-design.git ~/.claude/skills/anti-slop-design
```

If the skill is already installed for Codex, reuse the same checkout:

```bash
ln -s ~/.codex/skills/anti-slop-design ~/.claude/skills/anti-slop-design
```

Start a new session or reload skills, then invoke:

```text
Codex:       $anti-slop-design Design or review this interface...
Claude Code: /anti-slop-design Design or review this interface...
```

### Contents

- `SKILL.md` — skill workflow
- `references/slop.md` — complete Russian anti-slop framework
- `agents/openai.yaml` — Codex UI metadata; Claude Code uses the shared `SKILL.md`

### Author

Skill and Russian editorial framework created and maintained by [redactdeveloper](https://github.com/redactdeveloper).

### License

Mozilla Public License 2.0 (`MPL-2.0`). Modified MPL-covered files remain under MPL-2.0 when distributed, while the skill may be combined with differently licensed files, including proprietary ones. See `LICENSE` for the full text.
