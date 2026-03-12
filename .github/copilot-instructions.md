# aeo-demo-hr

## Project
AEO Demo for HR industry using HTML with Schema.org, llms.txt, FAQ, and AI-friendly markup.

## Conventions
- Use semantic HTML5 elements (header, main, footer, article, section)
- Include proper meta tags for SEO and AI crawlers
- Add Schema.org JSON-LD structured data for HR content
- Keep FAQ content in both human-readable and machine-friendly formats
- Use accessible markup with ARIA labels where needed

## Naming
- Use lowercase kebab-case for file names (e.g., hr-faq-page.html)
- Use descriptive class names reflecting content purpose
- Prefix Schema-related classes with "schema-" for clarity

## Architecture
- Single HTML pages for each content type
- Separate files for FAQ, landing pages, and documentation
- JSON-LD scripts embedded in `<head>` for SEO
- llms.txt at root for AI crawler discovery

## Commands
- No build commands required (static HTML)
- Validate HTML with W3C validator
- Test structured data with Google's Rich Results Test

## Do Not
- Do not use client-side JavaScript for core content rendering
- Do not skip Schema.org markup on pages
- Do not omit meta description tags
- Do not use non-semantic div elements where semantic tags exist
- Do not forget to include canonical URLs