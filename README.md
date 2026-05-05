# notoir-legal

Privacy Policy and Terms of Service for the [Notoir](https://github.com/AleksBlv/) journaling app.

Hosted on GitHub Pages: <https://aleksblv.github.io/notoir-legal/>

## Structure

```
.
├── index.md                 → /notoir-legal/
├── privacy/index.md         → /notoir-legal/privacy/
├── terms/index.md           → /notoir-legal/terms/
├── de/
│   ├── index.md             → /notoir-legal/de/
│   ├── privacy/index.md     → /notoir-legal/de/privacy/
│   └── terms/index.md       → /notoir-legal/de/terms/
└── ru/
    ├── index.md             → /notoir-legal/ru/
    ├── privacy/index.md     → /notoir-legal/ru/privacy/
    └── terms/index.md       → /notoir-legal/ru/terms/
```

## Placeholders

Both English documents currently use placeholders for personal/legal data.
Search-and-replace before publication:

- `{{LEGAL_NAME}}` — full legal name of the data controller
- `{{LEGAL_ADDRESS}}` — postal address (Impressum)
- `{{SUPPORT_EMAIL}}` — public support / DPO contact email
- `{{EFFECTIVE_DATE}}` — date the policy becomes binding (ISO 8601)
- `{{AGE_THRESHOLD}}` — minimum user age (`13` for COPPA, `16` for EU GDPR strict reading)
- `{{JURISDICTION}}` — governing law (e.g. "the Federal Republic of Germany")
- `{{COURT_VENUE}}` — exclusive court venue (e.g. "the courts of Berlin, Germany")

Once final values are agreed, German and Russian translations should be commissioned
or human-reviewed before publication.

## Enabling GitHub Pages

After pushing the first commit:

1. Go to https://github.com/AleksBlv/notoir-legal/settings/pages
2. Under "Build and deployment", set Source to **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)`, click Save
4. Wait ~1 minute, then verify: <https://aleksblv.github.io/notoir-legal/>

## License

Documents in this repository are intended solely for use as the public legal terms
of the Notoir application. Not licensed for reuse.
