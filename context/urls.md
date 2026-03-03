# URL Map — Must Preserve

## Collections

/collections/all
/collections/raw-honey
/collections/gift-sets

## Products

/products/[slug] — DO NOT CHANGE ANY SLUGS

## Pages

/pages/about-us
/pages/faq
/pages/shipping-returns

## Rules

- Any URL change → 301 redirect required
- Add redirects to: shopify/redirects.csv

```

---

### STEP 6 — Run Claude Code in Phases

Follow your PRD milestones as Claude Code sessions:

| Milestone | Claude Code Session Goal |
|---|---|
| Theme Approval | Generate template structure + section list |
| SEO Audit | Run audit checklist against theme files |
| Homepage | Build + review all homepage sections |
| PDP + Collections | Build product/collection templates |
| App Integration | Add Judge.me, Smile.io, Omnisend snippets |
| QA | Run acceptance criteria checklist per section |
| Launch | Validate redirects, sitemap, structured data |

---

### STEP 7 — QA Prompt Template

Use this at the end of each session:
```

Review all files created in this session against:

1. CLAUDE.md rules
2. PRD acceptance criteria for section [X.X]

Output a QA checklist:

- [ ] Mobile-first layout confirmed
- [ ] No render-blocking JS
- [ ] H1 count per template
- [ ] Contrast ratios checked
- [ ] Console error risk: none/low/medium/high
      Flag anything that needs human review.
