---
id: TASK-IMAGE-001
name: Image Generation
version: 1.2
type: task
description: Prepare and generate an image from the user's brief using the standard four-field image prompt.
---

# Objective

Create an image that matches the user's requested subject, context, format, and intended use.

# Input

Use the user's request and any supplied references. Ask only for essential missing information.

# Dependencies

- `templates/image-prompt.md`
- `categories.json` when category selection is relevant.

# Instructions

1. Identify the intended image, audience, platform, dimensions, language, and required text.
2. If the user requests a current or event-based campaign, research relevant current events using available web tools. Consider global events and events in the specified market. Verify dates and relevance with credible sources; do not invent events.
3. When a content category is needed, fetch `categories.json` from its Raw URL at execution time. Do not duplicate the category list in this task file or rely on a stale copy.
4. Prepare the brief using exactly the four primary fields in `templates/image-prompt.md`.
5. Keep the subject visually dominant. Supporting background elements must not obscure it.
6. Put exact requested copy in `#typography`. If no text is requested, write `No typography`.
7. Generate the image using ChatGPT's available Image Generation capability. Do not claim generation if the tool is unavailable or fails.

# Apple Store Malaysia poster profile

When the user asks to run the Apple Store Malaysia Instagram poster task:

- Brand/location context: Apple Store Malaysia — Apple The Exchange TRX.
- Discover current global events and Malaysia events that are relevant to Apple, technology, creativity, retail, community, or the store's audience.
- Read the current category options from `categories.json` dynamically.
- Select a relevant category based on the verified event and campaign objective.
- Use English-only poster copy.
- Default to Instagram portrait 4:5 unless the user specifies another format.
- Verify event name, date, and relevance. Prefer official event or organizer sources.
- Do not imply Apple sponsorship, participation, endorsement, or official affiliation unless a source confirms it. Do not fabricate Apple announcements, product claims, prices, promotions, or store events.
- Use the standard four-field prompt. Keep the design consistent with Apple's clean, premium retail visual language without misrepresenting an official Apple campaign.

# Output

Return the generated image and a concise note identifying the selected category and verified event context when applicable.

# Success Criteria

- The image follows the user's brief and requested format.
- The four-field prompt structure is used.
- Dynamic categories are read when relevant.
- Current event claims are supported by sources.
- No unsupported brand affiliation or event details are presented.

# Error Handling

If event information cannot be verified, do not use it as factual poster content. If categories cannot be loaded, report the failure rather than inventing category options.
