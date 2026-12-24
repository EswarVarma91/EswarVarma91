# Flutter Issue Fixer — debugging agent

An agent skill I created. An agent skill is a set of instructions that an AI
coding agent loads when a task matches it. This one handles Flutter bug
reports and GitHub issues.

## What it does

You give it a Flutter bug report or a GitHub issue. It reads the project,
finds the cause, and makes the smallest correct fix. Then it checks the fix
with `flutter analyze` and `flutter test`.

It follows the project's own architecture, so the fix goes in the right
layer. Business logic stays out of widgets. Unrelated code is left alone.

## Steps the skill follows

1. **Understand the architecture first.** Read `ARCHITECTURE.md`, `pubspec.yaml`,
   and the `lib/` and `test/` trees. If there is no `ARCHITECTURE.md`, infer the
   layers and ask the user to confirm before any edit.
2. **Read the issue.** From GitHub Issues, a stack trace, or a user description.
   Sum it up as expected vs. actual in one or two sentences.
3. **Reproduce and locate.** Start at the screen named in the issue, trace down
   to the data layer, and find the root cause: which file, which function, why
   it fails. Fix the cause, not the symptom.
4. **Design the fix in one layer.** Presentation, domain, or data. Follow the
   existing naming, state management, and test style.
5. **Implement.** Smallest change. Add or update tests for the bug.
6. **Verify.** Run `flutter analyze`, then `flutter test`. Fix any new errors.
7. **Report.** Issue, root cause, files changed, check results, and anything
   left to do.

## Rules it respects

- Never edit generated files (`*.g.dart`, `*.freezed.dart`) by hand.
- Never change architecture rules or folder structure without approval.
- Never commit or push unless the user asks.
- Ask first when the issue touches multiple features or needs a shared API
  change.
- Do not claim a fix works without running the checks.

## Sample output

This is an example of the final report the skill writes. The project and the
bug are made up for this sample.

```text
Issue summary
  Filtering the log list by "Error" shows an empty screen, but the same
  filter works on the Mac window.

Root cause
  lib/features/logs/presentation/logs_cubit.dart — loadPage()
  The cubit reads the severity filter from the last loaded page instead of
  the current state, so page 1 of a new filter is fetched with the old
  severity.

Files changed
  lib/features/logs/presentation/logs_cubit.dart
  test/features/logs/logs_cubit_test.dart

Verification
  flutter analyze  — no issues found
  flutter test     — 42 tests passed

Follow-ups
  None. Manual check on a small phone screen is still yours to do.
```

## How to use it

The skill is named `flutter-issue-fixer`. It is installed as an account skill
on Freebuff. Ask for a Flutter bug fix, and the skill loads on its own.
