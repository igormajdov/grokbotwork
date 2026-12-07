# grokbotwork

A public collection of generic Grok Bot assistant templates. Each assistant is a folder you can install as a Grok Bot, or reuse as drop-in instructions in Claude, ChatGPT, or Grok.

Templates here stay generic. They do not include personal data. You add your own place, menu, and accounts after install.

## Assistants

| Assistant | Folder | Description |
| --- | --- | --- |
| Kafana Asistent | [assistants/kafana-asistent](assistants/kafana-asistent/) | One bot for a small cafe or restaurant, with optional specialist roles, a morning briefing, and daytime checks. |
| Restaurant Assistant (USA) | [assistants/restaurant-assistant-us](assistants/restaurant-assistant-us/) | One bot for an independent US restaurant, cafe, bar, or food truck, with optional specialist roles, a morning briefing, and daytime checks. |

## Adding an assistant

Create one folder per assistant under `assistants/`, with a short lowercase id:

- `assistants/<id>/README.md` says what the assistant does and how to install or reuse it.
- `assistants/<id>/skills/<skill-name>/SKILL.md` holds one skill. The folder name is the skill name.
- `assistants/<id>/prompts/` holds paste-ready prompts assembled from those skills.

Add a row to the table above: the assistant name, a link to its folder, and a one-line description.

Shared license: [MIT](LICENSE), copyright grokbotwork contributors.
