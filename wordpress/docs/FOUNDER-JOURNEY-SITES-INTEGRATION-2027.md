# Founder History 2027 — Publication and Integration Instructions

**Founder and originator:** One Gregory Onegodian  
**Source:** Historical user conversations, connected public OneGodian.org WordPress pages and their displayed editorial copy  
**Target:** OneGodian.org Sites project and existing WordPress source  
**Status:** Source content committed; review and deployment not yet complete

## Material prepared
- `wordpress/pages/gregory-founder-journey-2027.md`: longform founder-life history, public-facing and evidence qualified.
- `wordpress/data/founder-history-placement-map-2027.json`: precise placement contract for 12 destinations and 11 historical timeline records.

## Preserved current public content
Existing WordPress pages inspected on January 1, 2027:
- `/journey/`: **member-only personalized Journey Center**, currently generated/managed by OneGodian Members. **Preserve the member workflow**, logged-in state, passbook, reflections, consent controls, login and plugin-managed content. Do not replace with founder biography.
- `/founder-history/`: founder editorial presentation, including idea/identity/code timeline.
- `/history-legacy/`: archive index and linked history destinations.
- `/creations-inventions/`: existing content describing ideas and developed systems.
- `/major-milestones/`: template may indicate no published records, despite historic visual card. New records require editorial review and evidence.
- `/about/founder/` and `/founder/`: distinct existing founder destinations, verify hierarchy and consolidate canonical references non-destructively.
- `/about/`: duplicate slug in site API; use exact IDs instead of assuming slug resolution.

## Proposed layout
1. Founder portrait/attribution and chronological title
2. Journey introduction and CAD origins
3. Naming OneGodian, 2000s/2009 history
4. Dated milestone scroller 2009–2027
5. Separate organizational development lanes for INO and ONEGODIAN, LLC
6. The Man Who Coded a Philosophy — idea to systems animated path
7. 2025 O-H-I / OMOS conceptual architecture diagram (labeled framework)
8. 2026 developer evidence cards: repo, branch, test, release, deployment status
9. OneGodian creations and projects explorer (categorize proposal/prototype/merged/deployed/verified)
10. Founder-authored essays, media and original archival documents
11. Related content / clear participation CTA
12. Privacy, sources, historical status and limitation disclosures

## Do not silently publish unverified personal or financial assertions
Birth-family identities, DNA/paternity history, privately shared life circumstances, private contact details, accounts, tokens, speculative net worth, disputed legal status or claims of scientific priority are not included. Public biography must reflect factual continuity; use legal names only when accurate, relevant and supported.

## Migration to linked Sites project
The current tool access supports WordPress reading and GitHub repository writes but **does not give direct authoring access to the ChatGPT Sites project** `appgprj_6a78d896a860819183e656afd687b607`. This PR is a handoff source, not proof of the Sites project's update.

To finish: import the reviewed Markdown as a public Founder Journey route; crosslink from founder-history and archive cards; preserve site visual design; build/preview desktop and mobile; review founder and legal sources; deploy and verify the served version. Existing WordPress managed pages require plugin-compatible authoring rather than force replacement.
