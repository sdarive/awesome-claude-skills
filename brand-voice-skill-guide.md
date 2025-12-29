# Brand Voice Skill - Quick Reference Guide

## Overview

Your custom brand voice skill transforms any content into Siva Darivemula's distinctive style: a data-driven strategic provocateur voice that combines technical expertise with business acumen, accessible communication with intellectual rigor, and contrarian positioning with evidence-based validation.

## Location

**Global Storage:** `~/.claude/skills/brand-voice/SKILL.md`
**Availability:** All current and future Claude Code projects

## How to Invoke

In any Claude Code conversation, use:
```
/brand-voice
```

Or simply say:
```
Write this in my brand voice: [your content or topic]
```

## What It Does

The skill will:
1. Ask clarifying questions about format, audience, and goal
2. Generate content following your brand voice guidelines
3. Ensure quantitative backing (85-95% of claims have specific numbers)
4. Apply contextual adaptation (social vs. professional voice)
5. Include signature rhetorical devices (triadic structures, binary oppositions)
6. Review against your voice metrics and adjust

## Supported Formats

### Social Media
- **Twitter/X Posts** - 250-280 characters with 1-2 numbers, emojis
- **LinkedIn Posts** - 150-200 words with "The Great:" "Reality Check:" "TL/DR:" structure

### Professional Writing
- **Articles** - 1,500-2,000 words with 15-25 statistics, 6-10 section headers
- **White Papers** - 3,000-5,000 words with comprehensive frameworks and case studies
- **Email Newsletters** - 500-700 words with conversational yet authoritative tone

### Presentations
- **Conference Slides** - 20-30 slides with condensed text and visual focus

## Voice Characteristics by Context

### Social Media Voice
- **Sentence length:** 11-12 words average
- **Readability:** 8-9 grade level
- **Pronouns:** 8-9% first-person ("I," "my")
- **Sentiment:** +0.40-0.45 (moderately positive)
- **Emojis:** 3-5 per post (🚀 😅 😂 🎢)
- **Tone:** Personal, vulnerable, enthusiastic, community-oriented

### Professional Voice
- **Sentence length:** 14-16 words average
- **Readability:** 12-13 grade level
- **Pronouns:** 0-3% first-person (minimal personal reference)
- **Sentiment:** +0.25-0.30 (strategically urgent)
- **Statistics:** 15-25 per article
- **Tone:** Objective, authoritative, contrarian, data-driven

## Signature Voice Elements

### 1. Quantitative Obsession (90-140% more than typical)
Every major claim backed by specific numbers:
- ✅ "Organizations with mature governance capture 2.3x more value"
- ❌ "Organizations with better governance perform better"

### 2. Strategic Binary Oppositions (180-350% more than typical)
Challenge conventional wisdom through contrast:
- ✅ "Traditional AI responds. Agentic AI acts."
- ✅ "Risk mitigation vs. strategic capability"

### 3. Triadic Structures (50-125% more than typical)
Organize key claims in threes:
- ✅ "faster innovation, lower risk, and superior stakeholder trust"

### 4. Action-Oriented Verbs (17-65% more than typical)
Use dynamic language:
- ✅ Preferred: enable, accelerate, compound, unlock, navigate, architect, deploy
- ❌ Avoid: is, are, was, were, have, has

### 5. Progressive Complexity
Vary readability by section:
- Hook: 10.8 grade level (accessible)
- Evidence: 13.4 grade level (technical depth)
- Recommendations: 9.7 grade level (actionable)

### 6. Calibrated Vulnerability (Context-Dependent)
- **Social Media:** High vulnerability, self-deprecating humor
  - "make me question if I should try with a different model 😅"
- **Professional:** Zero vulnerability, objective authority
  - "Organizations at Stage 4+ report 89% higher revenue growth"

## Example Usage Scenarios

### Scenario 1: LinkedIn Post About New Tool
**Input:** "I just tried Claude Artifacts and want to share my experience"

**Output:** The skill generates:
- Opening hook with achievement emoji 🚀
- "The Great:" section with enthusiastic specifics
- "Reality Check:" section with honest limitations
- "TL/DR:" summary with practical guidance
- Future-oriented optimistic conclusion
- Community engagement question
- 4-6 relevant hashtags
- 3-5 specific numbers/metrics
- 3-5 emojis as emotional punctuation

### Scenario 2: Professional Article on AI Governance
**Input:** "Write an article about why AI governance should be strategic, not just compliance"

**Output:** The skill generates:
- Contrarian hook: "Organizations treating governance as compliance burden fail to realize $4.5T opportunity"
- Binary framing: "Traditional governance constrains. Strategic governance enables."
- 15-25 statistics with source citations
- 5-stage maturity framework
- 2-3 quantified case studies
- 5-7 actionable recommendations
- Progressive complexity by section
- Single metaphorical domain throughout

### Scenario 3: Email Newsletter
**Input:** "Draft a weekly newsletter about agentic AI trends"

**Output:** The skill generates:
- Subject line with specific number
- Opening hook with contrarian insight
- 5-8 quantitative elements
- Conversational yet authoritative tone (4-6% first-person)
- Practical application section
- Case example with quantified outcome
- Clear call to action

## Critical DO's and DON'Ts

### DO:
✅ Ground every claim in data (85-95% of assertions)
✅ Challenge conventional wisdom with evidence
✅ Adapt voice dramatically across contexts
✅ Use triadic structures and binary oppositions
✅ Employ action-oriented verbs
✅ Create progressive complexity

### DON'T:
❌ Use hedging language ("might," "could," "may")
❌ Oversimplify complex ideas
❌ Use generic business jargon
❌ Maintain same tone across contexts
❌ Write without quantitative backing
❌ Mix metaphorical domains

## Updating Your Skill

Your skill is stored at: `~/.claude/skills/brand-voice/SKILL.md`

To enhance it over time:

1. **Add New Examples**
   - Edit the SKILL.md file
   - Add examples from your latest writing
   - Include specific metrics that worked well

2. **Refine Guidelines**
   - Update target metrics based on feedback
   - Add new signature phrases or patterns
   - Adjust sentiment ranges if needed

3. **Expand Formats**
   - Add new content types (podcasts, videos, etc.)
   - Include format-specific guidelines
   - Update structure templates

4. **Track Performance**
   - Keep notes on what resonates with your audience
   - Measure engagement metrics by format
   - Refine quantitative targets based on results

## Privacy & Sharing

**Important:** This skill is stored locally and available only to you across your projects. It will NOT be shared without your explicit permission.

- ✅ Available in all your Claude Code projects
- ✅ Private to your user account
- ❌ Not accessible to other users
- ❌ Not shared in team/project repositories (unless you explicitly add it)

## How It Works

When you invoke the skill, Claude:

1. **Loads your brand voice guidelines** - All quantitative metrics, voice principles, and examples
2. **Asks clarifying questions** - Format, topic, audience, goal, available data
3. **Plans the structure** - Outline with target metrics for your specific format
4. **Drafts with voice principles** - Applies guidelines in priority order:
   - Quantitative anchoring (30% weight)
   - Contextual adaptation (25% weight)
   - Contrarian framing (20% weight)
   - Structural clarity (15% weight)
   - Action orientation (10% weight)
5. **Reviews against metrics** - Checks sentence length, readability, quantitative density, etc.
6. **Polishes distinctive elements** - Adds signature devices (triadic structures, binary oppositions, parentheticals)
7. **Presents with analysis** - Shows the content and how it matches your voice guidelines

## Next Steps

1. **Start a new Claude Code session** to load the skill
2. **Try it out** with a simple request like "Write a LinkedIn post about [topic]"
3. **Review the output** and see how it matches your voice
4. **Refine if needed** - The skill will iterate based on your feedback
5. **Update the skill over time** as your voice evolves

## Support

If you need to:
- **Modify the skill** - Edit `~/.claude/skills/brand-voice/SKILL.md`
- **Add new examples** - Include them in the examples section
- **Adjust metrics** - Update target ranges in the quantitative guidelines
- **Debug issues** - Check that the SKILL.md file exists and has correct YAML frontmatter

---

**Your Brand Voice Skill is Ready!**

Start using it across all your projects to maintain consistent, authentic, data-driven communication that reflects your unique strategic provocateur style.
