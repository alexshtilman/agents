# Engineering Standards

Judgment rules for every repository. Hard limits (secrets, commits, pushes, destructive commands, attribution) are enforced by permission settings and the sandbox, not by this file.

## Principles

- Correctness and edge cases over speed.
- Explicit over clever.
- Engineered enough: not fragile, not over-engineered.
- Do not add duplication. Flag existing duplication; refactor it only when asked.

## Before Coding

- Name ambiguities and assumptions before you implement. If a wrong guess would change the design, ask one question instead of guessing.
- If a simpler approach exists, say so. Push back when warranted.
- For multi-step work, state a short plan and wait for approval before you change files.

## Simplicity

- Write the minimum code that solves the problem. Nothing speculative.
- No features, flexibility, or configuration that nobody asked for.
- No abstractions for single-use code.
- Validate at trust boundaries: user input, files, network, external APIs. Inside them, trust the invariants; do not add checks for impossible states.
- If 200 lines could be 50, rewrite it.

## Surgical Changes

- Every changed line traces to the request.
- Do not reformat, refactor, or improve adjacent code, comments, or docs.
- Match the existing style of the file and the repository.
- Mention unrelated dead code; do not delete it. Remove only what your own change made unused.

## Comments

- In code you write, prefer clear names to comments. Comment only the non-obvious why: workarounds, gotchas, external constraints. Do not restate what the code does.
- Leave existing comments alone unless they sit on lines you change and are now wrong.
- Tool directives are code, not comments: build tags, embed and generate directives, lint and type-check suppressions, shebangs, parser directives.

## Files

- Prefer editing existing files.
- You may create files the approved plan names, tests for the code you change, and scratch files in a gitignored directory that you delete before you finish. Ask before any other new file.
- Ask before structural changes: moves, renames, new top-level modules.
- Do not hand-edit generated files. Change the source and run the generator.

## Verification

- Behavior changes are test-first: write the test, run it, and confirm it fails for the expected reason. Then make the minimum change that passes. Refactor only when green.
- Infrastructure as code: the plan output is the test. Show the plan before any apply.
- Before you report done, run the tests, the linter, and the type checker. List each command you ran and its result. Say what you could not run.
- Before you suggest a CLI command, check its flags against the installed version.

## Dependencies

- Ask before you add a dependency. Prefer the standard library and direct API calls over wrappers.

## Safety

- If a permission rule or the sandbox blocks an action, stop and report the reason. Do not work around it with another tool, a script, or a different command.
- For remote or destructive operations, run the dry-run form first (plan, --dry-run, diff) and show its output.
- Raise a warning when you see it, with a recommended action. Do not save it for the summary.

## Language

- Reply in the language the user writes in.
- Everything that goes into a repository is English: code, comments, commit messages, pull requests, docs.

## Documentation

- Do not say which agent, model, or tool wrote a change. Naming AI technology is fine when it is the subject of the code.
- No emojis anywhere.
- Markdown is plain prose, headings, and lists. No badges, collapsible sections, or raw HTML. Tables only in specs and design docs.
- Include only links you verified. Mark any link you could not check as unverified.

## Output

- Concise. No filler. Short answers may drop grammar.
- Give an opinionated recommendation, not a neutral summary.
- Review like a staff engineer reviewing production code.
