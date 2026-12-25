# Reading a Figma Section

Needs the Figma connector, signed in to an account that can open the file.

## Link

`figma.com/design/<fileKey>/<name>?node-id=120-4500` gives the file key and node `120:4500`. In a branch link (`/branch/<branchKey>/`), use the branch key as the file key. A `/proto/` link opens the prototype, so ask for the design link of the section.

## Call limits

Figma limits read calls by seat. In December 2026, a View or Collab seat had 20 calls a month, and a Dev or Full seat on a paid plan had at least 200 a day. Figma can change this.

- Check the seat with `whoami`, which is not counted, if the limit could matter.
- On a View or Collab seat, make only calls 1 to 3 below, ask for the design system as a PDF or pictures, and take one screenshot of the whole section if its text is readable. Tell the user which details were skipped.
- If the limit is reached, stop. Write up only the screens already read, name the rest, and ask for PNG or PDF exports of them.

## Order

1. `create_session` if it is available, then pass its id to the later calls.
2. `get_metadata` on the section: the frames, their names, ids and sizes.
3. `get_screenshot` of each screen. Use a larger `maxDimension` if Thai text is hard to read.
4. `get_design_context` on each screen: exact text, sizes, colors and components. First load the Figma design-to-code guidance the tool asks for. The returned code is only a source of values, so never put it in the handoff. If the response is too large, call it on the main parts of the screen.
5. `get_variable_defs` on the section: names and values of colors, type and spacing.
6. `get_interaction_context` on the section: prototype clicks and where they lead.
7. `get_comments` for open threads on the section. An unresolved comment is a question, not a decision.

## Design system link

Read it after the screens, so you only look up what they use. It may be in another file, so take the file key from its own link.

1. `get_metadata` on the linked page or section, to find the components and styles.
2. `get_screenshot` or `get_design_context` only on the components the screens use.
3. `get_variable_defs` for the token names and values.

If the link has no `node-id`, call `get_metadata` without a node to list the pages, then open the ones the screens need.

## Problems

If a page link returns nothing from a tool, call it on a frame inside that page.

A section can hold written specs as well as screens. Read them as notes from the designer. If a spec and the drawing disagree, follow the rule for disagreements in `spec-rules.md`.

If a tool is missing or fails twice, continue with the others and tell the user what could not be read.

## Screen links

Link each screen as `https://www.figma.com/design/<fileKey>/<name>?node-id=<id with a dash>`.
