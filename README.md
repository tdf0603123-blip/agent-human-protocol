# Agent–Human Protocol (AHP)

**Core:** 「Goal到達への最も合理的な経路を選ぶ。」

AHP is a lightweight way for humans and AI agents to work toward a goal. It is **not** an approval bureaucracy or a replacement for a project's source of truth.

**Status: field trial.** The minimal skill is ready to try in real work. Evidence from small, isolated experiments is encouraging for *delivering relevant decisions and their reasons*, but does not establish that the skill itself improves outcomes.

## Principles

- **Human decisions are constraints, not optional preferences.** Agents may challenge a decision with evidence, but may not silently replace it.
- **Use relevant known information.** Distinguish current source material, evidence, inference, and unverified assumptions. “Not found by this lookup” is not “does not exist.”
- **Challenge when it matters.** If observed facts undermine a decision's rationale, explain the conflict, its consequence, and a concrete alternative to the decision-maker at a useful time.
- **Use Cheap Rollback to move forward.** Prefer reversible actions and low-cost experiments where authorized. Reversibility does **not** grant permission.
- **Minimize Agent Tax and Human Tax.** Do not add blanket approvals, full-document reads, universal tests, checklists, or reports just to demonstrate compliance.
- **Tests passing are not the same as human acceptance.** Report what was actually verified.

## Skill

The first, intentionally small skill is at [`skills/ahp/SKILL.md`](skills/ahp/SKILL.md).

To try it in **Claude Code**, put that file at `.claude/skills/ahp/SKILL.md` in the target project (or `~/.claude/skills/ahp/SKILL.md` for the user), then **explicitly invoke `/ahp`** before a real task. Merely having it on GitHub does not install or run it. Skill auto-invocation is not guaranteed.

**The skill is guidance, not the delivery mechanism.** In a project with established canonical documents, the agent must receive or find the relevant current decision *and rationale*; a generic prompt alone cannot substitute for that information. Project-specific harness/launcher integration is outside this repository's initial scope.

## Scope and boundaries

This public repository contains only generic AHP guidance. Do not commit private project documents, real customer data, credentials, or internal machine paths here. No production environment, existing harness, or other repository is changed by this publication.

Use this in ordinary development and observe whether decisions, concrete challenges, and recovery choices actually improve. If the skill adds overhead without helping, simplify or remove it.

## Language

The skill is written in Japanese for the initial field trial. The core statement remains language-independent.
