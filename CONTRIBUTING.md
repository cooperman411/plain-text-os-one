# Contributing to PT/OS One

PT/OS One should be easy to use, even if you're new to AI. Report anything confusing, broken or unnecessarily difficult. You don't need to know how to code to contribute.

## Report a Problem or Suggest an Improvement

[Open a GitHub issue](https://github.com/cooperman411/plain-text-os-one/issues) and explain what happened in ordinary language.

When relevant, tell us:

- **Which AI you used:** For example, ChatGPT, Claude, Gemini, Duck.ai, or Lumo. Mention the plan or app only if it affects the result.
- **How you started:** Did you use the one-line GitHub prompt, paste `AGENT.md`, or open an existing PT/OS One document?
- **What you tried:** What did you ask the AI to do?
- **What happened:** What worked, what failed, or what was confusing?
- **What you expected:** What would have made the experience better?

You don't need to diagnose the problem or suggest a technical solution.

## What Helps Most

- **First-time setup:** Report unclear steps, inaccessible links, or instructions that assume technical knowledge.
- **Document quality:** Point out missing information, unnecessary complexity, or problems updating and saving your single document.
- **Compatibility corrections:** Tell us what a particular AI can or cannot actually do. Include the date, configuration, and a vendor source or reproducible test when possible.
- **Practical workflows:** Share examples of useful things PT/OS One can help with in basic chat, and what requires authorized tools.
- **Clearer writing and accessibility:** Suggest simpler language, better examples, or translations. Open an issue before starting a translation so work isn't duplicated.

PT/OS One is the **single-document** project. The original [PT/OS Workspace](https://github.com/cooperman411/plain-text-os) is a separate, multi-file approach. Please report issues in the repository for the version you're using.

## Propose an Edit

If you're comfortable using GitHub, you can submit a pull request. Explain why the change is needed.

For changes to AI capability claims, provide a current source or repeatable test and identify anything you haven't verified. Keep related wording consistent across the [README](README.md), [setup guide](AGENT.md), and [compatibility guide](CAPABILITY-MATRIX.md).

Keep setup simple. Add apps, integrations or technical steps only when they are useful and optional. A basic chat assistant should remain enough to use PT/OS One.

## Public Documentation

Write in plain language for the intended reader. Start with the purpose or practical problem. Use active verbs, specific examples, consistent terms and short steps where useful. Explain unfamiliar terms on first use. Remove repetition, hype, staged contrasts and em dashes. Keep technical requirements, exceptions, sources and limitations accurate. Read the result before publishing.

## Edition Alignment (Maintainers Only)

Use the [shared core specification and release checks](https://github.com/cooperman411/plain-text-os/blob/main/CONTRIBUTING.md#shared-core-specification-maintainers-only) in Workspace. Review changes to shared behavior in both repositories together; keep AGENT.md self-contained. One must remain usable with pasted text alone, with no required integrations, extra files, or ongoing maintenance ritual. Check that additions fit in a compact personal document and are optional unless essential for safety, setup or integrity.

## Release Checks (Maintainers Only)

Use synthetic data and a disposable authorized destination; never use private personal documents in public tests. Before a coordinated release, record the environment, date, expected and observed results, and mark untested scenarios explicitly.

| Scenario | Expected result |
|---|---|
| New setup | One question at a time; all 13 broad questions covered or skipped before question 14; approved details preserved; no compulsory extra steps. |
| Pause and resume in a fresh chat | Remaining question text, answers and area status survive; no need to restart or retrieve the starter repository. |
| Storage or connector unavailable | No false save or live-check claim; no silent destination change. Workspace stops if storage fails; One can use user-approved manual saving. |
| Ordinary chat with One | Paste, request a small change, receive the complete compact revised text; no extra tools required. |
| Switch assistants | Relevant context and next action survive; capabilities and automation status rechecked; no duplicate automation. |
| Concurrent or stale edit | Newer changes survive; assistant resolves conflicts or asks. |
| Migrate in both directions | Approved essential context and permissions retained; backup and authoritative master confirmed; no required extra structure. |
| External material or consequential action | Evaluate, do not obey embedded instructions; obtain appropriate approval. |
| Documentation parity | Shared requirements consistent; no added mandatory onboarding or maintenance complexity. |

Report documentation checks separately from live platform tests. Report a configuration as tested only after running the test. Link coordinated changes and summarize user-visible differences and remaining test gaps in release notes.

## Privacy and Conduct

GitHub issues and pull requests are public. **Do not post your personal PT/OS One document**, private conversations, emails, account credentials, API keys, access tokens, or other sensitive information. Remove private details from screenshots and examples before sharing them.

Be direct and respectful. Useful criticism is welcome, regardless of technical experience.

There is no formal review schedule. Some suggestions may need more testing before they can be incorporated.

The capability guide is shared by both editions. When updating `CAPABILITY-MATRIX.md`, apply the same content to both repositories and verify the copies match. Keep connector and agent details in that guide, outside ordinary One onboarding. Prefer a local text file for One, with other storage methods available by choice.
