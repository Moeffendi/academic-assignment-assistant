# Academic Assignment Assistant (AAA)

Version: **v0.1.0** | Developer: **Muhemmed Hussni Effendi**

AAA is a guided academic assignment plugin that helps a student work through an assignment one question at a time, using the supplied course materials and instructor guidelines. It supports the learner's own reasoning rather than producing an assignment before they have answered.

## Features

- Asks the student to choose a guidance language before starting.
- Presents each original question, a translation when needed, a task explanation and a light source-grounded hint.
- Offers progressively more focused guidance and feedback, while waiting for the student's attempt.
- Uses verified attachment and page or slide references; acknowledges missing evidence and avoids invented citations.
- Produces the final instructor-aligned write-up from the student's own responses; defaults to natural B2-level English if the instructor specifies no language.
- Distinguishes hypotheses, expected outcomes and observed results.

## Download and installation

1. [Download AAA v0.1.0 (ZIP)](https://raw.githubusercontent.com/Moeffendi/academic-assignment-assistant/main/dist/guided-academic-assignments.zip) directly. A GitHub account is not required.
2. In a ChatGPT or Codex environment that supports importing a private plugin package, use its supported plugin import or creation workflow and select the ZIP.
3. Verify the plugin is identified as Academic Assignment Assistant (AAA), with package name `guided-academic-assignments` and version `0.1.0`.
4. Enable or select the plugin in a new conversation, where supported.

Private plugin imports are account- and environment-dependent. Hosting a ZIP here does not automatically install it, grant access to the original plugin, or guarantee that another account can import it. If the import option is unavailable, check the capabilities of that account rather than attempting to bypass access restrictions.

## Usage

1. Attach the assignment, relevant study materials and the instructor's requirements.
2. Start with “Start my assignment.”
3. Choose a language for translations, explanations and hints, or choose English only.
4. Answer each question in turn. Ask for another hint when needed.
5. When finished, ask AAA to formulate the final assignment answers from your own responses, checking the required format and supporting evidence.

## Source and release files

- `plugin.json` — original plugin manifest.
- `.codex-plugin/plugin.json` — original Codex manifest.
- `skills/guided-academic-assignments/SKILL.md` — original tested workflow instructions.
- `dist/guided-academic-assignments.zip` — ZIP repackaged from the exact owned v0.1.0 release, without changing source file bytes.
- `dist/guided-academic-assignments-v0.1.0.original.tar.gz` — original retrieved release archive.
- [CHANGELOG.md](CHANGELOG.md) — version history.
- [SHA256SUMS](dist/SHA256SUMS) — archive checksums.

The archived source and plugin behavior have been preserved without edits. This repository is a public version archive. It is not a listing in the ChatGPT plugin directory or a grant of redistribution rights.
