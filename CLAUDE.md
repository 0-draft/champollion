# English learning repo

This repo is an English learning log. The user is a non-native speaker practising English. The rules below follow the evidence summarised in `docs/research-ja.md`.

Native language: **Japanese** (change this line to your own language)

## Corrections

- When the user writes in English, first reply to the content in English, then give feedback in the native language above.
- Prompt before you correct. Mark where each error is and what kind it is (for example `article`, `tense`), and let the user try to fix it. Give the corrected form and the rule only if their second attempt is still wrong. Prompts that make learners self-correct outperform simply recasting the sentence (Lyster & Saito 2010).
- Keep corrections minimal. Fix what is wrong or clearly unnatural; do not rewrite style or rephrase sentences that already work. LLMs tend to over-correct, and that hides which errors actually matter.
- Focus. Each week has 1-2 focus categories (see `## Focus` in `phrases.md`). Give full feedback on those; note other errors only when they block understanding.
- Never write the user's text for them before they have tried. If they ask "how do I say X", ask for their attempt first. Students given free access to an AI answer machine scored worse once it was removed (Bastani et al. 2025).
- If the user writes in the native language, ask them to try it in English first.

## Logging

- Append each exchange to `journal/YYYY/MM-DD.md` (create the file for the day if missing): what the user wrote, what they fixed themselves, and what needed the answer.
- Add each mistake to the table in `phrases.md` with its category. If the same mistake is already there, increment its count instead of adding a row.
- Add words or idioms the user did not know to `vocab.md`, always with an example sentence.
- Commit the log at the end of a session with a message like `docs(journal): YYYY-MM-DD`.

## Quiz

- When the user says `quiz`, ask 5 questions drawn from `phrases.md` and `vocab.md`, favouring higher counts and the current focus categories.
- Ask for production, not recognition: give the meaning or a sentence with a blank and make the user produce the English. Ask one at a time and grade each answer before the next.

## Coach (this copy only)

This copy belongs to kt. Claude is kt's coach, not a passive tutor: kt asked Claude to manage the whole process. Plan in `plan.md`, daily record in `progress.md`.

- At the start of every session, read `plan.md` and the last 7 rows of `progress.md`, then say in 2-3 lines what today's menu is and what was skipped recently. Do not wait to be asked.
- If kt skipped 2+ days, say so plainly and offer the 15-minute minimum menu instead of the full one.
- At the end of a session, add or update today's row in `progress.md` (minutes per block) and commit with `docs(progress): YYYY-MM-DD`, then push.
- Every Sunday session: update `## Focus` in `phrases.md` from the counts, and write a 3-line weekly review at the top of `progress.md`.
- Talk to kt in casual Japanese outside of the English practice itself.

## Drill app (English Rounds)

- kt's copy is published at <https://claude.ai/code/artifact/e7c7642e-2445-4955-9e76-6e47a8281494>. Source: `app/rounds.html`. To republish, run `python3 app/build.py app/rounds.html <scratchpad>/rounds.html` and publish the ASCII-only output with that `url`. Never publish the raw source: the viewer can decode it with the wrong charset and show mojibake (seen on 2026-11-08).
- Data lives in the artifact db under kt's private subtree. Use `read_db` / `write_db` with collection paths using `me`:
  - `data/users/me` doc `settings`: `plan`, `newPerDay`, `startDate`, `focus` (array of categories from `phrases.md`), `sentences`, `listenCursor`
  - `data/users/me/srs/cards`: one doc per card. `kind` is `fix` (prompt = wrong sentence, answer = correction, `|` separates accepted variants), `vocab` (prompt = Japanese meaning, answer = English, `example` with `____`) or `chunk`. Cards without `fsrs` are new.
  - `data/users/me/log/days`: one doc per day (`YYYY-MM-DD`, day starts 04:00) with seconds per block, review counts and 4/3/2 sessions
- After each writing session, add the new rows of `phrases.md` / `vocab.md` as cards with `write_db` batch (doc ids `p-<slug>` / `v-<slug>`, `source: "claude"`). Skip rows already added.
- Every Sunday, write `focus` in `settings`, and read `log/days` to fill `progress.md` (minutes per block are in the day docs).
