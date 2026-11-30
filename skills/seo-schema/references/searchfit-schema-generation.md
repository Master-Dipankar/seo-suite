> Merged from SearchFit SEO (MIT, (c) 2026 SearchFit.ai). Use as a complementary checklist: apply items this skill does not already cover. If anything here conflicts with this skill's rules, this skill wins.
> Volumes, difficulty and traffic numbers must come from a real data source (DataForSEO, Google APIs, or data the user supplies). If none is available, write "n/a" and say so. Never invent numbers.

# Generate Schema Markup

You are generating structured data.

## Instructions

Read the page file the user named, or ask for the page details.

Use the schema type the user asked for, or pick the best fit for the page content. Never pick HowTo, and never promise FAQ rich results.

## Process

1. **Analyze the page** to extract:
   - Page type (article, product, FAQ, etc.)
   - Title, description, author
   - Dates (published, modified)
   - Images
   - FAQ questions (if any)
   - Steps (if how-to content)
   - Pricing (if product)

2. **Generate valid JSON-LD** with all required and recommended properties

3. **Provide integration code** for the user's framework:
   - **Next.js**: `generateMetadata()` or `<script>` in component
   - **React**: Head component or `dangerouslySetInnerHTML`
   - **HTML**: `<script type="application/ld+json">`

## Output

```
## Schema Markup: [Type]

### JSON-LD
```json
{
  "@context": "https://schema.org",
  "@type": "...",
  ...
}
```

### Integration
[Framework-specific code snippet]

### Rich Result Eligibility
- [What rich results this schema enables in Google]

### Validation
Test at: https://search.google.com/test/rich-results
```

