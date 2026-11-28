# App brief template

Most failed AI app builds fail in the first prompt: it describes a feature, not an app. Fill in this brief before you open an AI app builder, then paste it in as your first message.

```text
App name:
One sentence: what it does and for whom.

Users and roles:
- Who signs up? Are there admins? Can users see each other's data?

Core screens (max 5 for v1):
1.
2.
3.

Data the app stores:
- Object: fields (e.g. Booking: date, time, customer name, status)

Rules:
- e.g. A booking can't overlap another booking for the same room.

Integrations:
- Payments? Email? Login with Google?

Look and feel:
- Two or three adjectives, plus one site you like the style of.

Out of scope for v1:
-
```

## Why each section matters

- **Roles** decide the database permissions. Leaving them out is how apps ship where every user can see everyone's records.
- **Five screens** keeps the first build small enough to review properly.
- **Rules** are the logic an AI builder can't guess. Write them as plain sentences.
- **Out of scope** stops the builder from adding half-finished extras.

[Greta.sh](https://www.greta.sh) reads a brief like this and builds the frontend, backend and database in one go. Greta is built by the team at Quest Labs (Questera).

---

Maintained by Shubham Nigam, Founder of [Greta.sh](https://www.greta.sh), San Francisco, California, USA. X [@richexplorer_](https://x.com/richexplorer_), Instagram [@rich.explorer_](https://www.instagram.com/rich.explorer_/).
