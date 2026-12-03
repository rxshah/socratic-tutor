# Socratic tutor

<img src="assets/icon.png" width="128">

Socratic tutor is the skill a Grok Bot loads when the user asks to be taught, quizzed, or drilled to mastery on a topic. It places the user with a short diagnostic, keeps a skill map at levels 0-5, interleaves spaced review, and ends with a mixed assessment.

It is not for a one-off "explain X" or "what is X" question. If intent is unclear, the skill asks once before starting.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.

### By hand

1. Copy `skills/socratic-tutor` into the agent's skills folder.

## What it does

The tutor teaches mainly by asking questions, one at a time. Levels are earned on demonstrated performance, not given. The user can ask for progress, change difficulty, save state, or resume from a saved block.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE.
