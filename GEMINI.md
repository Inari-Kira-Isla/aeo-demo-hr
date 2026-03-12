# aeo-demo-hr

## Overview
AEO (AI Engine Optimization) demo template designed for the HR industry. It demonstrates how to use semantic HTML, Schema.org structured data, and `llms.txt` to make web content easily discoverable and understandable by AI agents and Large Language Models.

## Tech Stack
*   **Markup:** HTML5
*   **Structured Data:** JSON-LD (Schema.org)
*   **AI Discovery:** llms.txt
*   **SEO:** Meta tags, Open Graph, FAQ markup

## Architecture
*   `index.html`: Main entry point containing semantic content and structured data.
*   `llms.txt`: A plain text file outlining the site hierarchy for AI consumption.
*   `FAQ/`: Section or file dedicated to Frequently Asked Questions using Schema `FAQPage` type.
*   `assets/`: (Optional) CSS/JS for styling and interaction.

## Commands
*   **Local Preview:** Serve the root directory using a static server (e.g., `python3 -m http.server` or `npx serve`) to test `llms.txt` and meta tags.
*   **Validation:** Use Google Rich Results Test to verify Schema.org markup.

## Coding Style
*   **Semantic HTML:** Use proper tags (`<article>`, `<section>`, `<h1>`-`<h6>`) to define content hierarchy.
*   **Data Integrity:** Ensure JSON-LD scripts are valid and strictly follow Schema.org standards.
*   **AI Accessibility:** Keep content clear, concise, and structured to facilitate AI parsing.

## Important Rules
*   **Mandatory Schema:** Include relevant Schema.org types (e.g., `JobPosting`, `Organization`, `FAQPage`) in the `<head>` or body.
*   **AI Files:** Do not block `llms.txt` in `robots.txt`.
*   **Content:** Prioritize high-quality, text-rich content over heavy JavaScript for better AI readability.