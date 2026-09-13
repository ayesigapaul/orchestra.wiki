# How Work Flows

1. **An issue.** It is opened from a template, which applies a `kind/` label and `status/triage`.
2. **Triage.** An `area/` label, a `priority/` label and a milestone replace `status/triage`. On the
   [[Project Board]], the item gets a Status and a Size.
3. **A decision, when one is needed.** The issue carries `status/needs-decision` until an ADR settles
   it. An ADR is proposed, validated if it names a validation step, then accepted. A decision is
   never argued out in code, and an Accepted ADR is superseded rather than edited.
4. **A branch** named `<type>/<kebab-description>`, taken from `main`.
5. **A pull request** whose title is a Conventional Commit with a scope, because the title becomes
   the squash commit. Every check must be green, and every conversation resolved.
6. **A merge**: squash only, signed, and linear. `main` stays green, and a red `main` is
   `priority/p0-critical`.

[`CONTRIBUTING.md`](https://github.com/ayesigapaul/orchestra/blob/main/CONTRIBUTING.md) has the
detail, and the reasons behind each step.
