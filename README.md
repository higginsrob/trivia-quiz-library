# Trivia questions

Questions for the worktree-agent trivia quiz, one file per topic in `topics/`.

The first line of a file is its header: `{"format":1,"topic":"History","description":"..."}`. Every other line is one
question: `id`, `question`, four `choices`, the `answer` (one of them), `why`, `difficulty` (easy, medium, hard),
`quality` (3 great, 2 good, 1 weak), `source` (opentdb, ai, triviaapi, opentriviaqa, opentrivia, openquizcommons) and, for a question taken out
of use, `retired` (manual, duplicate, not_factual, dull).

Each question has the licence of its source; see LICENSE. Some may not be used commercially.

To contribute, fork this repo, set your fork as the push address in the app, push, and open a pull request. Keep a
question's `id` and `source` when you edit it. A new question's `id` is any unused 40-digit hexadecimal number.
Retire a question rather than deleting its line.
