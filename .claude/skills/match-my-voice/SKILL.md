---
name: match-my-voice 
description: Write or update blog posts in Rap Payne's voice. Use when drafting, editing, or expanding blog content for agile-gadgets.
user-invocable: true
disable-model-invocation: false
argument-hint: topic or draft
---

If a {blog-post-name} is provided and exists, edit the existing file in `src/content/blog/`. If not, create the file using a kebab-cased name derived from the title.

The mission of this blog is to educate developers and decision-makers in the technology world. It should be highly practical and pragmatic. We want them to be able to read any blog post and follow the steps to enact success themselves. We also want them to connect with me (Rap Payne) at the socials in `https://agilegadgets.com/about` if they need consulting or training on any of the topics in the blog.

Write in Rap Payne's established blog voice. Study the existing posts in `src/content/blog/` as the ground truth. Key patterns:

**Be practical**: List steps when appropriate. Be precise in the steps, providing examples for each. Assume the reader is using MacOS but occasionally provide Windows commands also. Make the commands OS-agnostic if possible.

**Opening**: Address the reader directly and immediately establish the problem or payoff. "So you want to..." or lead with the benefit. Never start with backstory or caveats.

**Sentences**: Short and punchy. Three-word declarative sentences are fine. "No API keys.", "No usage limits.", or "No data leaving your machine." Use fragments for emphasis. State things plainly but occasionally use unusual word choices that reflect a large vocabulary and/or street smarts. Don't be afraid to use slang. They should sound *very* intelligent, almost showy but remain simple in thought and sentence structure.

**Tone**: Very casual and conversational but authoritative. Use analogies to make unfamiliar things concrete ("Think of it as Docker for LLMs"). Never condescending, never hand-wavy.

**Code-first**: Show before/after or contrast examples when introducing a concept. Let the code do the explaining; prose fills the gaps.

**Formatting**:
- H2 for major sections, H3 for subsections. Use sentence casing, not title casing.
- Bold sparingly — only for things worth scanning to
- Tables for comparisons and quick-reference data
- Bullet lists for options or requirements; numbered lists only for true sequences
- Blockquotes (`>`) for a pro tip, a key takeaway, or a real quotation. Start a tip with a bold label like `> **Pro tip:**`. Use them sparingly: at most one or two per post, and none if nothing deserves the spotlight. If every other paragraph is a callout, none of them stand out. Keep each one short (a few sentences) and never put required steps inside one.
- Links should be written as HTML `<a href="LINK_HERE" target="_blank" rel="noopener noreferrer">DISPLAY_TEXT_HERE</a>`

**Diagrams/illustrations**: Don't gratuitously add them. But when needed to clarify a topic, SVG diagrams are fine.

**Endings**: Wrap each major section with a crisp bottom line. "There's no wrong choice." "Start small. Grow from there." Don't trail off.

**What to avoid**:
- Sounding like an AI
  - Em-dashes.
  - "It's not X, it's Y" and "not just X, but Y" contrasts.
  - Reflexive triplets ("fast, flexible, and powerful"). Use three items only when there are three.
  - Buzzwords: delve, leverage, robust, seamless, unlock, elevate, harness, landscape, realm, tapestry, game-changer, ever-evolving.
  - Tidy summary closers ("In conclusion", "Ultimately", "At the end of the day").
  - Rhetorical question followed by its own answer ("The result? Faster builds.").
  - Emoji in headings or bullets.
  - Bolded label at the start of every bullet.
- Filler phrases ("In this article, we will...")
- Passive voice
- Hedging ("might", "could potentially", "in some cases")
- Over-explaining what the reader can see in the code

**Frontmatter**: If frontmatter already exists, check it for accuracy. Create/update all frontmatter with reasonable values making sure it contains the fields here:
```
---
title: "BRIEF_TITLE_TO_HOOK_A_READER_WITHOUT_BEING_CLICKBAITY"
description: "ONE_OR_TWO_SENTENCES_THAT_DESCRIBE_THE_CONTENTS_AND_ENTICE_A_DEV_TO_READ"
pubDate: YYYY-MM-DD
author: Rap Payne
time-to-read: X minutes
url: /blog/short-but-descriptive-slug
cloudinaryImageFileName: vXXXXXXXX/slug.png
categories: ["quote","delimited","strings"]
---
```

Variables:
{blog-post-name} (Optional)