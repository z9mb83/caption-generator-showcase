# Ad & Caption Generator — Matrimonial Profiles

> Writes and repairs matrimonial profile ads and Instagram captions straight from a Google Sheet, with AI output that is checked before it is used.
> **This is a project showcase. The source code lives in a private repository.**

---

## The problem

A matrimonial agency keeps hundreds of profiles in one sheet. Each one needs a print-style ad and an Instagram caption. Written by hand, they came out in different formats, with wrong genders and ages, and with leftover placeholders.

## How it works

```text
 profile row in a Google Sheet
   → code builds the fixed 13-point ad
     and the Instagram caption layout
   → AI (OpenAI, Gemini or Claude) writes
     only the short personal lines
   → checks: gender, ages, placeholders
   → ad, caption + 18 hashtags, QA notes
```

- **Structure in code, words from AI.** The layout is assembled in code, so every row looks the same. The model only writes the short personal sentences.
- **Every AI answer is checked** for the right gender, ages that match the profile, and placeholders before it is written to the sheet.
- **QA notes** record what was fixed on each row and anything that needs a human decision.
- **Style from examples.** About 100 clean reference rows set the voice.

## In the sheet

A custom menu offers:

- **Repair** selected rows without AI (free), keeping the wording and fixing known errors
- **Repair with AI**, rewriting into one consistent voice while keeping the facts
- **Generate** only the empty rows. It continues automatically past Apps Script's 6-minute limit and can be stopped.
- **Regenerate** selected rows, after asking first
- **QA check** that reports problems without changing any text
- A **settings panel** for voice, tone, length, hashtag count, creativity and gender default, which can preview up to 3 AI versions of a row

The API key is stored in the user's private script properties, never in the code or the sheet.

## Testing

A Node test suite with a mock Apps Script runtime and synthetic profiles runs 33 checks with no Google account. Real exports are never committed, because they contain personal data.

## Stack

`Google Apps Script` · `Google Sheets` · `OpenAI` · `Gemini` · `Claude` · `Node.js tests`

## Related

- [Portfolio](https://z9mb83.github.io/portfolio/) · [GitHub profile](https://github.com/z9mb83)
