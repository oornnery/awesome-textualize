# Contributing

First off, thanks for taking the time to contribute!

## Adding to the list

If you know a project built with [Textual](https://github.com/Textualize/textual) or [Rich](https://github.com/Textualize/rich) that is not listed here, feel free to add it.

### Guidelines

- **Project must be related to Textualize** -- built with Textual, Rich, or directly supporting the ecosystem.
- **One project per PR** -- keeps reviews fast and focused.
- **Alphabetical order** -- add entries in alphabetical order within their category.
- **Use the list format** -- `- [Name](URL) - Short description.`
- **Descriptions should be concise** -- one line, no more than a sentence.
- **Libraries and widgets go in "Libraries & Widgets"** -- not in the app categories. If it's a package you import, it's a library.
- **Standalone apps go in their functional category** -- Developer Tools, System & Infrastructure, etc.
- **No duplicates** -- search the list before adding.
- **Link to the project's main page** -- GitHub repo preferred. Use the canonical URL, not shortlinks.
- **No commercial/promotional spam** -- projects must be genuinely useful and open source (or free).

### Format

```markdown
- [Project Name](https://github.com/user/project) - Short description of what it does.
```

### Categories

| Category                       | What goes here                                                           |
| ------------------------------ | ------------------------------------------------------------------------ |
| Official Projects              | Projects maintained by the Textualize organization                       |
| Libraries & Widgets            | Packages you import to build Textual apps (widgets, components, effects) |
| Developer Tools                | Standalone dev tools (IDEs, debuggers, viewers)                          |
| System & Infrastructure        | Monitoring, Docker, SSH, databases, hardware                             |
| Productivity & Task Management | Todo, notes, kanban, time tracking                                       |
| Data & Databases               | SQL clients, data viewers                                                |
| File Management & Search       | File browsers, recovery, viewers                                         |
| Communication & AI             | Chat, LLM clients, social media                                          |
| Creative & Fun                 | Games, art, music                                                        |
| Learning & Tutorials           | Docs, cookbooks, courses                                                 |
| Testing & Dev Tools            | Testing frameworks, editor plugins                                       |
| Misc & Specialized             | Niche apps that don't fit elsewhere                                      |

## Pull request process

1. Fork the repository.
2. Create a new branch: `git checkout -b add/my-project`.
3. Add your entry in the correct category, in alphabetical order.
4. Run `rumdl check README.md` to lint the markdown.
5. Commit with a descriptive message.
6. Open a pull request against the `main` branch.

## Reporting issues

Found a broken link, outdated entry, or miscategorized project? Open an [issue](https://github.com/oornnery/awesome-textualize/issues/new).
