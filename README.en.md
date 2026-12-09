# DersTakip

DersTakip is an Android app that helps students preparing for Türkiye’s YKS and LGS exams log their study sessions, plan their week, and revisit questions they got wrong.

[Türkçe](README.md) · [English](README.en.md)

[Development blog](https://derstakipp.hashnode.dev/) · [Developer links](https://linktr.ee/mehmetamedurey)

## Who is it for?

It can be hard to keep separate notes on where you left off in a workbook, which subjects you studied this week, and which questions to try again after a practice exam. DersTakip brings these together around your study log. For example, a note saying “Today I spent 35 minutes on 20 physics questions about motion” becomes a record of the subject, topic, question count, and time spent.

## What can you do with it?

The features below are described in the [developer’s articles](docs/kaynaklar.md). This repository contains the project overview and documentation. The features have not been independently tested for this repository.

| What you want to do | How DersTakip helps |
| --- | --- |
| Log a study session | Describe your work in a sentence, adjust your weekly tasks, and mark topics as complete. |
| Pick up where you left off | Track time and question counts, and see how much of each workbook you have finished based on the tests you complete. |
| Plan the week | Completed topics and your question-solving pace help shape your weekly subject plan. You can move a missed task to a catch-up list. |
| Understand a question | Use a photo to review the solution steps and see what might have tripped you up. If only the second statement is unclear, say so in the focus note. |
| Revisit a mistake | The error archive keeps missed questions with their subtopics. Spaced repetition brings them back for another attempt. |
| Find a workbook | The on-device catalog can suggest matches for an incomplete or differently spelled title. Workbook lookup works without an internet connection. |
| Prepare revision notes | Choose a short summary or a detailed explanation to create PDF notes that suit the way you study. |
| Compare weeks | Charts show how your study time and effort are distributed across subjects and how that distribution changes from week to week. |
| Track a study streak | Logged study sessions advance your streak. Marking a planned rest day keeps the streak intact. |
| Focus on a session | Use the Pomodoro timer to time a session. If you leave the app while it is running, a reminder helps you return. |

## How was it built?

The Android interface uses Kotlin and Jetpack Compose. Study records are stored in Cloud Firestore, and the administration and analytics panel uses Python. The [architecture notes](docs/mimari.md) explain how changes reach the screen, why workbook matching works offline, and how PDF notes are produced.

## What’s next?

The [roadmap](docs/yol-haritasi.md) covers the developer’s goals for relating study effort to practice exam results, estimating when a break might help, and running language models on the device.

## Feedback and contributions

To report a bug or suggest a feature, open the matching form in the repository’s **Issues** tab. If something in the documentation is missing or inaccurate, follow the [contribution guide](CONTRIBUTING.md).

**Developer** · [Mehmet Amed Ürey](https://github.com/mehmetamedurey) · [Source articles and update dates](docs/kaynaklar.md)

If you find DersTakip useful, you can support it with a ⭐ and share your suggestions in Issues.
