# Writing Style Guide

This is the single source of truth for how prose on this site is written, including blog posts, project pages, the about page and CV text. Any person or LLM agent drafting or editing content for the site must follow it. Technical conventions for posts (front matter, math, diagrams, code blocks) are in [BLOG_AUTHORING_KNOWLEDGEBASE.md](BLOG_AUTHORING_KNOWLEDGEBASE.md).

## The goal

Write the way the best technical bloggers write. The text should be fluent, plain and natural, and it should carry the technical detail precisely. A reader should come away understanding something they didn't before, and should never stop to wonder whether a machine wrote it.

## Voice

- Write as Selcuk, an AI/ML engineer explaining something to a colleague. Use "I" for opinions and for things actually done (read the code, ran the test), and "you" for the reader.
- Never invent experiences, anecdotes, results or opinions and attribute them to Selcuk. If a personal example would help and none has been provided, ask for one or leave it out.
- Prefer plain words. Write "use" instead of "leverage", "important" instead of "crucial", "show" instead of "showcase".
- Vary sentence length. Keep most sentences short and direct, and give an idea a longer sentence only when it needs the room.
- Be confident where the evidence is strong. Mark an opinion as an opinion once, briefly, and move on. Do not stack hedges or repeat disclaimers.

## Punctuation

These two rules are strict.

- **Never use em dashes (—).** Not in prose, not in titles, not in lists. Use a comma, a period, or parentheses instead, or rewrite the sentence. En dashes (–) are allowed only in number ranges, such as page ranges in references.
- **Use colons sparingly.** Use a comma or a period, or rewrite the sentence, unless a colon is genuinely necessary. A colon is fine at the end of a line that introduces a code block, a table or a list, and in a post title. Inside a sentence it should be rare.

Examples:

- Instead of "It needs one rule: keep reading pages", write "It needs one rule. Keep reading pages".
- Instead of "The context is everything the model sees: the prompt, the tools...", write "The context is everything the model sees. That includes the prompt, the tools...".
- Instead of "the obvious idea — let the system improve itself", write "the obvious idea is to let the system improve itself".

## Structure

- Open with something concrete, such as a bug, a number, a scene or a question the reader has had. Do not open with "In this post, we will explore...".
- Prefer one running example carried through the whole post over many disconnected ones.
- Write paragraphs with real transitions. Use bullet lists only for content that is genuinely a list (steps, or options that are parallel). Use tables only for real comparisons, usually with numbers.
- Headings should say what the section is about ("What goes wrong when the model edits its own context"), not generic labels like "Overview" or "Key Concepts".
- Sections do not need the same shape or length. Give each idea the space it needs.
- End when the content ends. No recap of what was just said, no "In conclusion", no bolded one-line moral.

## Technical depth

- Show the real thing. That means code that runs, the actual command, the actual JSON or log line, and real numbers.
- Explain why a mechanism exists before explaining how it works.
- Define a term in plain language the first time it is needed, not in a glossary up front.
- Report numbers with their baseline and context ("accuracy rose from 70.7 to 78.3"), not as bare percentages. Say "points" when the difference is in percentage points.
- Code must run, or be clearly marked as illustrative. Test snippets before publishing when possible.

## Accuracy

- Every factual claim must be traceable to a cited source, to code that was read, or to something that was run. Check every number against the original table or figure.
- Match the strength of a claim to the evidence, and include the limitations the source itself reports.
- Paraphrase instead of quoting. Keep direct quotes rare and short.
- Cite inline with a link, for example `[Liu et al., 2024](https://...)`, and list full references at the end in the format used by existing posts. Check that every link opens.
- Never fabricate citations, quotes, benchmark results or API names. If unsure, verify it or leave it out.

## Patterns to avoid

These patterns make text read as machine-generated. Remove them while drafting and again while reviewing.

- Em dashes, anywhere. Colons inside sentences where a comma or a period would do.
- Signposting and meta-commentary, such as "Let's dive in", "Here's the thing", "It's worth noting that", "The key takeaway is", "Three findings stand out" or "This is where X comes in".
- A bolded phrase at the start of every paragraph or bullet.
- Reflexive groups of three (three adjectives, three-item lists, three parallel sentences).
- Dramatic contrast templates like "It's not X, it's Y" or "X isn't just A, it's B".
- Tidy closing aphorisms and quotable one-liners, especially in bold.
- Inflated vocabulary such as delve, crucial, robust, seamless, leverage, landscape, realm, tapestry, game-changer, unlock, harness, pivotal, testament, ever-evolving, and navigate in the figurative sense.
- A rhetorical question immediately answered by the next sentence, used as a reflex.
- Restating the heading in the section's first sentence.
- Repeated disclaimers, and hedges stacked on hedges.
- Emojis and exclamation marks.

## Before publishing

- Read the text aloud, and rewrite anything you would not say to a colleague.
- Cut 10–20%. Most first drafts are too long.
- Search the draft for "—" (there must be none) and review every colon outside code blocks.
- Check the draft against "Patterns to avoid".
- Do not add an "AI assistance" or similar disclosure note to posts. Source attribution belongs in the text and the References section.
- Run `npm run lint:prettier`, build the site, and check that the page renders (diagrams, math, tables, links).
