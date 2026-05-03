# State

Persistent state for Serafina, distilled from `src/lib/db/schema.ts` of the
upstream Next.js project. Each `*.schema.md` is a single state slice —
storage type (file or folder), filesystem path, and JSON-Schema for the
contents.

## Defaults

- File state lives at `state/<name>.json`.
- Folder state lives at `state/<name>/` and contains one `<key>.json` per
  record (e.g. one per date).
- All persisted JSON files in `state/` are gitignored (`.gitignore`).
  Schemas (`*.schema.md`) are tracked.

## Bootstrapping

```bash
bin/serafina state init       # creates empty files
bin/serafina state validate   # checks every file conforms to its schema
```

## Slices

| Name                     | Storage | Path                              |
| ------------------------ | ------- | --------------------------------- |
| profile                  | file    | state/profile.json                |
| blueprint                | file    | state/blueprint.json              |
| genius                   | file    | state/genius.json                 |
| soulprint                | file    | state/soulprint.json              |
| interview-answers        | folder  | state/interview-answers/          |
| offers                   | folder  | state/offers/                     |
| journey-progress         | file    | state/journey-progress.json       |
| mind-profile             | file    | state/mind-profile.json           |
| conversations            | folder  | state/conversations/              |
| rituals                  | folder  | state/rituals/                    |
| goals                    | file    | state/goals.json                  |
| streaks                  | file    | state/streaks.json                |
| notifications            | folder  | state/notifications/              |
| user-baselines           | file    | state/user-baselines.json         |
| meditation-sessions      | folder  | state/meditation-sessions/        |
| emergence-sessions       | folder  | state/emergence-sessions/         |
| inspired-actions         | folder  | state/inspired-actions/           |
| soul-interview-evals     | folder  | state/soul-interview-evals/       |
