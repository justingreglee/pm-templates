# pm-templates

Lightweight discovery and prompting templates for technical PMs.

Maintained by [Justin Lee](https://github.com/justingreglee) — Principal Technical Product Manager, 20+ years across PM, engineering, and consulting. These are two templates I actually use to ship features.

## What's inside
- **[Product discovery template](product-discovery-template.md)** — a PRD scaffold that frames the problem, outcomes, solutions, and risks. The [discovery-agent](https://github.com/justingreglee/pm-ai-agents/tree/main/discovery-agent) uses this as its guide: when you ask Claude Code to draft a PRD, the agent walks the template section-by-section and produces a working doc.
- **[Prompt template](prompt-template.md)** — the 7-component structure I use when prompting LLMs (role, instructions, context, examples, reasoning steps, output formatting, constraints). The agents in [pm-ai-agents](https://github.com/justingreglee/pm-ai-agents) are written against this same structure.

## When to use it
At the front of a project — before scoping engineering work, while you're still defining the problem and pressure-testing solutions. They're meant to live as working docs you revisit as discovery progresses, not one-and-done artifacts.

## How to use it
The templates are designed to be driven by an agent, not filled out by hand:

1. Install [pm-ai-agents](https://github.com/justingreglee/pm-ai-agents) into your Claude Code setup.
2. Ask Claude Code to draft a PRD (or run the relevant agent). The [discovery-agent](https://github.com/justingreglee/pm-ai-agents/tree/main/discovery-agent) reads `product-discovery-template.md` as its guide and walks you through it section-by-section, asking the questions the template raises.
3. The output is a working PRD that lives alongside your project — revisit and re-run the agent as discovery progresses; the template is a checklist for what you still need to learn, not a script to complete in one sitting.

You can also use either template standalone — copy it into Notion, Google Docs, or a Markdown file and fill it in yourself.

## Example

A snippet from the product discovery template:

```markdown
## 🧠 1. Define the Problem (Desirability)

**Customer Segment:** Who is this for?
**Problem Statement:** What problem are we trying to solve?
**Competitors:** How do competitors solve the problem?
**Why Now?:** What makes this urgent or important?
**Evidence of the Problem:**
- Customer interviews
- Support tickets
- Usage analytics
- Surveys / NPS / feedback
```

## Contributing
Issues and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for the bar and the fastest path to a yes.

## License
MIT — fork, adapt, ship.
