# PromiseLand API — Entity relationship (ERD)

This document mirrors the **table view** ERD in `pencil-new.pen` (section H). Types are indicative; adjust in migrations as needed.

---

## Tables

### `users`

| Column       | Type        | Notes        |
| ------------ | ----------- | ------------ |
| **id**       | bigint      | PK           |
| email        | varchar     |              |
| created_at   | timestamptz |              |

### `user_profiles`

| Column         | Type    | Notes |
| -------------- | ------- | ----- |
| **id**         | bigint  | PK    |
| user_id        | bigint  | FK → `users.id` |
| display_name   | varchar |       |

### `sessions`

| Column      | Type        | Notes |
| ----------- | ----------- | ----- |
| **id**      | bigint      | PK    |
| user_id     | bigint      | FK → `users.id` |
| expires_at  | timestamptz |       |

### `lessons`

| Column    | Type    | Notes |
| --------- | ------- | ----- |
| **id**    | bigint  | PK    |
| title     | varchar |       |
| position  | int     |       |

### `challenges`

| Column     | Type    | Notes |
| ---------- | ------- | ----- |
| **id**     | bigint  | PK    |
| lesson_id  | bigint  | FK → `lessons.id` |
| title      | varchar |       |

### `challenge_tests`

| Column        | Type   | Notes |
| ------------- | ------ | ----- |
| **id**        | bigint | PK    |
| challenge_id  | bigint | FK → `challenges.id` |
| stdin         | text   |       |

### `hints`

| Column        | Type   | Notes |
| ------------- | ------ | ----- |
| **id**        | bigint | PK    |
| challenge_id  | bigint | FK → `challenges.id` |
| body          | text   |       |

### `submissions`

| Column        | Type   | Notes |
| ------------- | ------ | ----- |
| **id**        | bigint | PK    |
| user_id       | bigint | FK → `users.id` |
| challenge_id  | bigint | FK → `challenges.id` |

### `submission_results`

| Column         | Type    | Notes |
| -------------- | ------- | ----- |
| **id**         | bigint  | PK    |
| submission_id  | bigint  | FK → `submissions.id` |
| passed         | boolean |       |

---

## Relationships (foreign keys)

| From table            | Column(s)        | To table              | To column | Cardinality |
| --------------------- | ---------------- | --------------------- | --------- | ----------- |
| `user_profiles`       | `user_id`        | `users`               | `id`      | **1 : 1** (one profile per user) |
| `sessions`            | `user_id`        | `users`               | `id`      | **1 : N**   |
| `challenges`          | `lesson_id`      | `lessons`             | `id`      | **1 : N**   |
| `challenge_tests`     | `challenge_id`   | `challenges`          | `id`      | **1 : N**   |
| `hints`               | `challenge_id`   | `challenges`          | `id`      | **1 : N**   |
| `submissions`         | `user_id`        | `users`               | `id`      | **1 : N**   |
| `submissions`         | `challenge_id`   | `challenges`          | `id`      | **1 : N**   |
| `submission_results`  | `submission_id`  | `submissions`         | `id`      | **1 : N**   |

`submissions` is the bridge between **users** and **challenges** for attempts (composite logical relationship via `user_id` + `challenge_id`).

---

## Join / progress tables (referenced in design, not expanded in the Pencil mock)

These are typical for lesson and challenge progress tracking:

| Table                    | Typical FKs |
| ------------------------ | ----------- |
| `user_lesson_progress`   | → `users.id`, → `lessons.id` |
| `user_challenge_progress`| → `users.id`, → `challenges.id` |

Add columns such as `completed_at`, `percent`, `last_attempt_at`, unique constraints on `(user_id, lesson_id)` / `(user_id, challenge_id)` in migrations.

---

## Diagram (Mermaid)

Paste into GitHub, Notion, or any Mermaid-capable viewer.

```mermaid
erDiagram
  users ||--|| user_profiles : "user_id"
  users ||--o{ sessions : "user_id"
  users ||--o{ submissions : "user_id"
  lessons ||--o{ challenges : "lesson_id"
  challenges ||--o{ challenge_tests : "challenge_id"
  challenges ||--o{ hints : "challenge_id"
  challenges ||--o{ submissions : "challenge_id"
  submissions ||--o{ submission_results : "submission_id"

  users {
    bigint id PK
    varchar email
    timestamptz created_at
  }

  user_profiles {
    bigint id PK
    bigint user_id FK
    varchar display_name
  }

  sessions {
    bigint id PK
    bigint user_id FK
    timestamptz expires_at
  }

  lessons {
    bigint id PK
    varchar title
    int position
  }

  challenges {
    bigint id PK
    bigint lesson_id FK
    varchar title
  }

  challenge_tests {
    bigint id PK
    bigint challenge_id FK
    text stdin
  }

  hints {
    bigint id PK
    bigint challenge_id FK
    text body
  }

  submissions {
    bigint id PK
    bigint user_id FK
    bigint challenge_id FK
  }

  submission_results {
    bigint id PK
    bigint submission_id FK
    boolean passed
  }
```

Optional extension (progress tables only sketched in the diagram footer):

```mermaid
erDiagram
  users ||--o{ user_lesson_progress : ""
  lessons ||--o{ user_lesson_progress : ""
  users ||--o{ user_challenge_progress : ""
  challenges ||--o{ user_challenge_progress : ""
```

---

## Legend

- **PK**: primary key (bold `id` rows in tables above).
- **FK**: foreign key; arrow direction in the diagram is parent → child (referencing side).
- In the Pencil ERD, **`<`** on connector lines marks the **many** side of **1 : N** relationships.
