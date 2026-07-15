# flutter-accessibility-audit

An AI-assisted accessibility review workflow for Flutter apps, focused on screen reader
(VoiceOver / TalkBack) usability.

Drop [SKILL.md](SKILL.md) into your project, and your AI coding assistant gains a structured
audit checklist, a report format, a conservative fix policy, and a manual VoiceOver test plan
template — all informed by patterns from a production audio app used daily by blind users.

## What this is (and isn't)

This is a **first-pass audit**, not a magic accessibility fixer. It's good at catching the
mechanical problems — unlabeled buttons, missing roles, fragmented focus, state that only
exists visually — before a real user has to trip over them. It cannot tell you whether your app
*makes sense* when experienced through audio alone. That still requires turning on VoiceOver
yourself, and ultimately, feedback from real screen reader users. The skill is honest about
this, and every audit it produces ends with a manual test plan.

## Installation

The skill is a single markdown file. How you "install" it depends on your tool:

### Claude Code

Copy the folder into your project's skills directory:

```bash
mkdir -p .claude/skills
cp -r flutter-accessibility-audit .claude/skills/
```

Or install it globally for all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r flutter-accessibility-audit ~/.claude/skills/
```

Claude Code picks it up automatically — just ask for an accessibility audit and the skill
triggers. You can also invoke it explicitly with `/flutter-accessibility-audit`.

### VS Code + GitHub Copilot

Add the contents of `SKILL.md` to your repo's Copilot instructions:

```bash
mkdir -p .github
cat flutter-accessibility-audit/SKILL.md >> .github/copilot-instructions.md
```

Or keep it as a standalone file and attach it to Copilot Chat as context
(*Add Context → Files → SKILL.md*) when you want to run an audit.

### Cursor

Save it as a project rule:

```bash
mkdir -p .cursor/rules
cp flutter-accessibility-audit/SKILL.md .cursor/rules/flutter-accessibility-audit.mdc
```

Set the rule's trigger to "Agent Requested" (or mention `@flutter-accessibility-audit` in
chat) so it loads when you ask for accessibility work.

### Any other AI assistant

Paste `SKILL.md` into the conversation (or your tool's system/context mechanism), then use the
commands below. It's just markdown — the frontmatter at the top is metadata for tools that
support it and is harmless everywhere else.

## Usage

Once the skill is in context, use natural language:

| Say this | To get |
|---|---|
| `audit accessibility` | Full audit of the app (or a directory) with a structured report |
| `review this screen for screen reader usability` | Deep-dive on one screen, including a simulated swipe-through |
| `fix safe accessibility issues` | Only the low-risk, obvious-intent fixes get applied; everything else stays flagged |
| `create voiceover test plan` | A filled-in manual test script for a screen or flow |

### Example

```
> audit accessibility in lib/features/player/
```

Produces a report like:

```markdown
# Accessibility audit — Player feature — 2026-07-14

## Summary
Strong foundations: play/pause buttons expose stateful labels and loading states use live
regions. The biggest risk is the mini player overlay, which is excluded from semantics
entirely. 1 critical / 3 should-fix / 2 nice-to-have.

## Critical issues
- **File:** `lib/features/player/mini_player.dart`
  **Component:** Mini player overlay
  **Problem:** Entire overlay wrapped in `ExcludeSemantics`; play/stop unreachable.
  **Why it matters:** Sighted users can always see and tap it; VoiceOver users can't reach
  playback controls at all once they leave the player screen.
  **Suggested fix:** One labeled `Semantics` node exposing play/stop as custom actions.
  **Disposition:** HUMAN-REVIEW — restructuring an overlay changes navigation flow.
...
```

## What to do with the results

1. **Apply the safe fixes** (`fix safe accessibility issues`) and review the diff like any
   other PR.
2. **Triage the flagged issues.** Grouping, custom actions, and announcement wording are
   product decisions — make them deliberately.
3. **Run the manual test plan.** Turn on VoiceOver, turn on Screen Curtain, and use your
   screen with your eyes closed. Write down every place you get stuck.
4. **Get it in front of real screen reader users.** That's the actual finish line — this tool
   just clears the path to it.

## Origin

This skill was created for the FlutterCon USA talk **"What Blind Users Taught Me About Building
Better Flutter Apps"** by Dave Faliskie. The checklist and patterns come from lessons learned
building and maintaining a production social-audio app after it unexpectedly found an audience
of blind users — including the fixes that worked, and the mistakes that had to be found by real
people first.

## License

MIT — use it, adapt it, ship it. If it helps your app work better with a screen reader, it did
its job.
