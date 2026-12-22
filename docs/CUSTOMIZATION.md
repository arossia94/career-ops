# Customization Guide

## Profile (config/profile.yml)

This is the single source of truth for your identity. All modes read from here.

Key sections:
- **candidate**: Name, email, phone, location, LinkedIn, portfolio
- **target_roles**: Your North Star roles and archetypes
- **narrative**: Your headline, exit story, motivation, superpowers, proof points, and optional `variants`

### Sector / archetype narrative variants

One motivation line rarely fits every industry. Write a general `narrative.motivation`, then add variants for the sectors or archetypes you apply to:

```yaml
narrative:
  headline: "ML Engineer turned AI product builder"
  motivation: "I want to own ML systems end to end and see their impact in real usage."
  variants:
    - name: "Fintech"
      match:
        sectors: ["fintech", "banking", "payments"]
      motivation: "I want to build the models that are right when real money is on the line."
    - name: "Health"
      match:
        sectors: ["healthtech", "biotech"]
      headline: "ML Engineer building AI for clinical teams"
      motivation: "I want my work to shorten the path from data to a better treatment."
```

For each offer the system detects the sector (next to the archetype) and picks the most specific matching variant: sector + archetype > sector only > archetype only > general. A variant's fields replace the general ones; anything it leaves out falls back to the general value. The chosen variant is recorded in the report's Block A and drives the CV summary, cover letter, "why this role" answers, emails and interview pitches. Variant text is treated like your CV: rephrased, never invented. Full rules: `modes/_shared.md` → "Sector Detection and Narrative Resolution".
- **compensation**: Target range, minimum, currency
- **location**: Country, timezone, visa status, on-site availability

## Target Roles (modes/_profile.md)

The archetype table in `_profile.md` determines how offers are scored and CVs are framed. Edit the table to match YOUR career targets:

```markdown
| Archetype | Thematic axes | What they buy |
|-----------|---------------|---------------|
| **Your Role 1** | key skills | what they need |
| **Your Role 2** | key skills | what they need |
```

Also update the "Adaptive Framing" table to map YOUR specific projects to each archetype.

## Portals (portals.yml)

Copy from `templates/portals.example.yml` and customize:

1. **title_filter.positive**: Keywords matching your target roles
2. **title_filter.negative**: Tech stacks or domains to exclude
3. **search_queries**: WebSearch queries for job boards (Ashby, Greenhouse, Lever)
4. **tracked_companies**: Companies to check directly

## CV Template (templates/cv-template.html)

The HTML template uses these design tokens:
- **Fonts**: Space Grotesk (headings) + DM Sans (body) -- self-hosted in `fonts/`
- **Colors**: Cyan primary (`hsl(187,74%,32%)`) + Purple accent (`hsl(270,70%,45%)`)
- **Layout**: Single-column, ATS-optimized

To customize fonts/colors, edit the CSS in the template. Update font files in `fonts/` if switching fonts.

## Negotiation Scripts (modes/_shared.md)

The negotiation section provides frameworks for salary discussions. Replace the example scripts with your own:
- Target ranges
- Geographic arbitrage strategy
- Pushback responses

## Hooks (Optional)

Career-ops can integrate with external systems via Claude Code hooks. Example hooks:

```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "echo 'Career-ops session started'"
      }]
    }]
  }
}
```

Save hooks in `.claude/settings.json`.

## States (templates/states.yml)

The canonical states rarely need changing. If you add new states, update:
1. `templates/states.yml`
2. `normalize-statuses.mjs` (alias mappings)
3. `modes/_shared.md` (any references)
