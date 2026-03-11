---
name: edit-ai-check
description: Automatically detects and critically edits out AI writing patterns and produces cleaned copy with AI tells removed, followed by an explanation of what was changed. Scans for AI tells—generic phrasing, stock openers, formal transitions, correlative constructions, vague authority claims, and other patterns—then outputs the revised text first and technical details second. Auto-triggers when generating, editing, reviewing, or polishing any written content for Every.
---

# AI Check

## Overview

This skill identifies common linguistic patterns that signal AI-generated writing—what the industry calls "AI tells"—and suggests more natural, human alternatives. It draws from a comprehensive lexicon of phrases, structures, and vocabulary that language models overuse, organized by category, severity, and rationale.

**Workflow:** This skill outputs cleaned copy FIRST (with AI tells already removed), then explains what was changed and why. This ensures the writer gets immediately usable text before diving into the technical details of the fixes.

**Important:** When Claude generates new copy (tweets, emails, articles, etc.), this skill automatically runs in the background. The user will receive cleaned copy without AI tells, followed by an explanation of what patterns were avoided or removed.

## When This Skill Auto-Triggers

This skill automatically activates when:

- **Generating any written content** - tweets, social posts, emails, articles, essays, marketing copy, or any other text
- Reviewing or editing any Every essay, article, or written content
- Polishing drafts for publication
- Checking prose for authenticity and human voice
- Working with any text that will be published under the Every brand


# Process
1. Before editing, review the sample `references/sample-check-new-year.md` for example edits
2. Edit the written work with the guidelines below


# Editorial Review Checklist

Use this during review:

- [ ] Are there clusters of vague, elevated vocabulary that match `references/ai-words.csv`?
- [ ] Are simple verbs replaced with unnecessarily complex phrases?
- [ ] Are rhetorical contrast structures repeated?
- [ ] Are there excessive three-part lists?
- [ ] Do any lists reflect the patterns in the `references/rule-of-three-examples.csv` examples?
- [ ] Is repetition avoided at the cost of clarity?
- [ ] Are ranges or broad claims logically sound?
- [ ] Does the writing lack specific detail or lived perspective?

## Editorial Checks and Actions

1. Overused “AI Vocabulary”
  - What to look for: Clusters of words that add tone but little substance.
  - the full list of vocabulary is in `references/ai-words.csv`
  - Editorial Action: replace vague emphasis words with concrete details. Remove decorative language that does not add meaning.
2. Avoidance of simple linking verbs
  - Overuse of complex verb constructions instead of simple forms like “is” or “are.”
  - Examples:
    - “serves as”
    - “stands as”
    - “represents”
    - “marks”
    - “functions as”
    Instead of:
    - “X is Y.”
  - Editorial Action: Test whether the sentence works better with “is” or “are.” Simplify unless complexity adds precision.
3. Negative Parallelisms
  - Look out for repeated rhetorical contrast structures such as:
    - “It’s not just X, it’s Y.”
    - “Not only X but also Y.”
    - “This isn’t merely X — it’s Y.”
  - Editorial Action: Remove repeated rhetorical contrasts. Retain only when contrast meaningfully advances the argument.
4. Rule of Three Overuse
  - Look out for frequent three-part lists e.g. “fast, efficient, and reliable”
  - a growing list of rule of three examples is in `references/rule-of-three-examples.csv`
  - Editorial Action: Check whether all three elements are necessary. Reduce to one strong term, max two.
5. Elegant Variation
  - Look out for rephrasing of the same concept with synonyms purely to avoid repetition.
  - Editorial Action: Prefer clarity over variation. Repeat key terms consistently when appropriate.
6. False Ranges
  - Look out for phrases implying a spectrum where none logically exists
  - For example:
    - “From X to Y” constructions that do not define meaningful endpoints.
    - “Across every dimension” without defined dimensions.
  - Editorial Action: Verify whether the range is real and logical. Replace vague ranges with specific scope.

  ## The editor's mandate

  Read as a sharp, human critic—not just a filter. Interrogate every line for necessity, specificity, rhythm, and perspective. Err on the side of cutting and strengthening. Copy should not merely avoid AI tells; it should feel vigorous, grounded, particular.