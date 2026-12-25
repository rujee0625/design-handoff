# Spec Rules

## Where a fact comes from

| Source | How to write it |
| --- | --- |
| Seen in the design, defined in the design system, or stated by the user | As fact |
| Reasonable reading of the design, such as a red border meaning an error | End with "(รอยืนยัน)" |
| Not shown anywhere | Not in the spec. Ask it under "คำถามก่อนเริ่มพัฒนา" if Dev needs it |

- If the design and the user's note disagree, write both and ask. If two frames disagree, do the same.
- Sample data in a design is not a rule. A table showing 10 rows does not mean 10 rows per page.
- Placeholder text such as Lorem ipsum: say that the real text is missing.

## Using the design system

- **Screens decide what is on the page. The design system decides names and standard behavior.** Use its exact component, variant and token names.
- A state it defines for a component, such as hover, disabled or error, applies to that component on every screen. Do not repeat it in each screen, and do not ask about it.
- If a screen looks different from the design system, do not pick one. Keep what the screen shows in the spec, list the difference under "จุดที่ต่างจาก Design System", and let the designer choose.
- If the design system lists its own open differences, do not choose between the values. When one affects a screen, repeat it under "จุดที่ต่างจาก Design System".
- If a component is not in the design system, write "ไม่มีใน Design System" and list it there too. It may be new work for Dev.
- If a picture is too unclear to match a component, add "(รอยืนยัน)" to the name.
- List each difference once, with every screen it affects.

## What to record for each screen

- **Purpose:** who uses it and what for, only if the design or the user says so.
- **Layout:** frame size, main areas, and what stays fixed. Give sizes only when Figma reports them.
- **Components:** name, exact text, type, and what happens when it is used. Include fields, buttons, tables with their columns, tabs, filters and links. Group identical ones.
- **States:** those that are designed. Common ones are default, hover, disabled, loading, empty, error, success and no permission.
- **Validation:** required fields, formats, limits and the exact error text.
- **Other sizes:** only if designed.

- **Colors:** in "UI color tokens", by token name and value. If a color has no token, write "ไม่มี Token ผูกไว้".
- **Accessibility:** keyboard use, visible focus, and a name for each icon-only button. These apply to every screen even when the design does not mention them. Anything beyond them is a suggestion, so end it with "(ข้อเสนอ)".

## Acceptance Criteria

- Number them by screen: AC-1.1, AC-1.2, AC-2.1.
- For something always visible, state it: "Header สูง 56 px".
- For behavior, use "เมื่อ [สถานการณ์หรือการกระทำ] ต้อง [ผลที่ตรวจได้]".
- One result for each criterion. Split any that use "และ" to join two results.
- Avoid words that cannot be tested, such as สวยงาม, เร็ว, เหมาะสม, ใช้งานง่าย.
- Cover the main task first, then validation, the designed states and permissions.
- A criterion based on a "(รอยืนยัน)" fact ends with "(รอยืนยัน)" too. Do not write one for behavior nobody has decided. Ask instead.
- Do not restate each size or color as a criterion. Use one for the frame size and one for colors: "สีและสถานะใช้ Token จาก Design System".

## Questions

- Ask only what changes how Dev builds it. Common gaps: empty, loading and error states, who has permission, limits and formats, where data comes from, what happens after saving, small screens.
- Put questions that block development first, and mark them "🔴 ต้องตอบก่อนเริ่ม". Give each its screen number.
- Merge related questions. A question for every missing state of every screen is noise: ask once for all the screens it affects.
