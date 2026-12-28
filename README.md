# Claude skills for designers

I'm Emilie Mazurek, a senior product designer. These are Claude skills I've built, free for you to use. There's one so far.

## UX case study to presentation

When there's too much on the screen, the audience stops listening to you. They're reading. So I built a Claude skill that turns your case study into a sparse, story-led interview deck.

**What it does**

- Strips your case study down to the story beats, in the order you already told it.
- Suggests the visual for each slide.
- Writes your talking points into the speaker notes.
- With the Pitch MCP connected, builds the deck in your Pitch template. Without it, you get a slide-by-slide plan to paste into any slide tool.

**[Download the skill (.zip)](https://github.com/mazureke/claude-skills/raw/main/ux-case-study-to-presentation.zip)** or [read it first](ux-case-study-to-presentation/SKILL.md).

### How to install

**Claude app**

1. Download the zip above. Don't unzip it.
2. In Claude, open **Plugins**, click **Add**, then **Upload plugin**. If your menu says **Customize** instead, go to **Skills**, click **+**, then **Create skill** and **Upload a skill**.
3. Add the zip.

Skills need code execution turned on in Claude. If your menus look different, [Anthropic's guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the latest steps.

**Claude Code**

Move the `ux-case-study-to-presentation` folder into `~/.claude/skills/`.

### How to use it

Ask Claude to "turn my case study into an interview deck", then share a link, a PDF or the text. It asks a few quick questions (your interview length, who's interviewing you) and shows you the full plan before it builds anything.

### Credits

Built on presentation and storytelling work by Jeff White, Lena Kul and Femke van Schoonhoven.

## Want more like this?

I share free UX resources, plus a letter once a month around what I'm learning as a senior product designer. [Get them in your inbox](https://dandydesign.ca/go/github-claude-skills).

## License

[MIT](LICENSE). Use it, change it and share it. Just keep my name on it.
