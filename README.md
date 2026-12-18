# WONDER WHY 623 — 10,000-question edition (development v1.0)

The full numerical target is implemented: exactly 10,000 unique top-level question records, with an explanation, distinct follow-up question and follow-up answer for each. The collection contains:
- 180 previous individually authored starter questions.
- 9,820 case-based inquiry questions generated from 100 author-developed knowledge themes and 982 different theme/context combinations. Each case explores ten separate reasoning tasks: mechanism, measurement, experiment, assumptions, improvement, trade-offs, scale, alternatives, limits, and prediction.
- 20 main subject areas; 10,000 separate follow-up questions (not counted toward the main target).

The scenario-based questions deliberately reuse underlying principles across applications. The collection is **not** 10,000 separately researched factoids or 10,000 individually written bespoke explanations. It is an original learning library; it is not a collection of Elon Musk quotations or claims about his thinking. The bank remains an educational draft: the starter collection has 13 further-reading links; other entries have not undergone full question-by-question source verification, subject-matter review, or semantic duplicate review. Exact text uniqueness has been verified.

## Features
Search, 20 category filters, knowledge-theme and question-type filters, 24-result pagination, Daily Wonder, random and next question, favorites, explored and unexplored, deeper-answer reveal, local notes and journal.

## Run
Open the standalone HTML with a suitable browser, or host this folder on a static HTTPS host for PWA install and offline caching. No account is required. Data is stored locally on the device/browser; clearing browser data may erase personal progress. It does not include a backend or external AI; the app is configured for static GitHub Pages hosting. The PWA manifest and service worker are included but actual Safari installation, rendering, performance and offline caching have not been tested.

## Build and verify
The optimized self-contained index.html reconstructs the identical validated question bank from compact, embedded profile data at page load. The original full question record JSON and generator remain preserved in the previous development archive. The verification compared all 10,000 reconstructed records against the previous version.

Earlier versions v0.1 and v0.2 remain untouched. This is a separate development release; it is not an owner-approved canonical baseline.

## Wonder Explorers v1.2
Approved original cartoon explorer artwork, animated sparkle effects (reduced-motion preference honored), all 20 topic illustrations on selectors and question cards, browser text-to-speech for questions, explanations, follow-ups and deeper answers, one discovery star per unique explored question, and a curated 24-question Little Explorer mode with shorter explanations. Full 10,000 main question bank and existing local progress remain intact. Speech voice and availability depend on the device, and the full bank has not been individually reviewed for early-childhood level.

## Galaxy v1.3
Approved Bruno and Rockie magnifying-glass icon installed across PWA icon sizes. New starry blue-purple galaxy backdrop and high-contrast navy/gold reading panels on all views. Question data, topic art, read-aloud and local storage unchanged.
