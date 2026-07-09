# Prompt Library

A collection of reusable AI prompts for meeting preparation, facilitation, transcription processing, documentation, RAID management, and follow-up communications.

## Contents

- Advance Materials
- Meeting Header with Invitees
- AI Disclaimer
- Meeting Transcript Cleanup
- Meeting Minutes
- Meeting Notes
- Meeting Enhancements
- RAID Updater
- RAID Elements
- Key Decision Documentation
- Follow-up Email
- Next Meeting Agenda

---

# Advance Materials

## Email

For this meeting, compose this advance email

Hi everyone—just a quick reminder about our _____________ meeting on ____ at ___ o’clock.

Let me know if a new item needs to be added.

Agenda Outline:
- Housekeeping
- Open items
- Walk-on/New items

---

# Meeting Header with Invitees

Create meeting notes header including a list of invitees as a comma separated list of names (first last) from this meeting invite and RSVP table.

Requirements:
- Remove the "To" and "CC"
- Sort alphabetically by first name
- Include me at the end as:
  Vic Divecha (facilitator)

Invitee list must have two sections:
- Required
- Optional

Under both sections include:
- Accepted
- Declined
- No Response

---

# AI Use Disclaimer

This document was AI-assisted and may contain transcription, attribution, summarization, or formatting errors. Please verify information before taking further action.

---

# Meeting Transcript

Cleanup this transcript I will paste next.

Requirements:
- Keep verbatim
- Add line breaks between dialog
- Don't use markdown H1, H2, etc.
- Don't add inline source citations
- Retain timestamps and names
- Interpret meeting date, time, and invitees from meeting header if available
- List invitees in alphabetical order as a comma separated list of first and last names
- Verify proper nouns and acronyms before creating final output

---

# Meeting Minutes

Create meeting minutes from this transcript and meeting invite (if available).

Requirements:
- Spare no detail
- Don't use markdown H1, H2, etc.
- Use formatting (bold, italics, etc.) to distinguish sections
- Don't add source citations
- Group items by topic
- Add start and end timestamps when available to section headers
- Don't add commentary at the start
- Don't add suggested next steps or ideas at the end
- No inline citations

Also:
- Interpret meeting date, time, and invitees from meeting header
- List invitees in alphabetical order as a comma separated list of first and last names
- Verify spellings of proper nouns and acronyms before creating final output

---

# Meeting Notes

Create meeting notes using this structure:

Executive Summary:
- Summarize all progress and next steps in 20 words
- Add 3–4 bullets containing numbers and quantities mentioned
- Add follow-ups grouped by owner
- Add key decisions
- Add concise notes by topic (60 words each)

Requirements:
- No source citations
- No markdown H1, H2, etc.
- Use formatting (bold, italics, etc.) to distinguish sections
- Don't add bracketed production instructions
- Don't add prompt suggestions at the end
- Confirm proper noun spellings before rendering output

---

# Meeting Enhancements

Interpret meeting date, time, and invitees from the attendance file.

List invitees in alphabetical order as a comma separated list of first and last names.

Generate:
- SWOT Analysis
- RAID Log

---

# RAID Updater

Based on the minutes, develop RAID log entries using the attached RAID Log and export as a new Excel file.

Requirements:

- Start new items with ID
- Set:
  - Work = UCC
  - Workstream = Neurosurgery Transition

Detail field requirements:

The Detail field should begin with a short SBAR paragraph under 400 characters:

- S:
- B:
- A:
- R:

After the SBAR, insert a carriage return and include timeline events:

Format:
mm/dd: 8 word summary of event

---

# RAID Elements

## Progress / Next Steps

Create two single sentences of 25 words each.

Sentence 1:
PROGRESS:

Sentence 2:
NEXT STEPS:

Insert a carriage return after each sentence.

## SBAR

Create a single paragraph under 400 characters.

Use:
- S:
- B:
- A:
- R:

Separate sections with carriage returns.

---

# Key Decision (Short Form)

Create a short SBAR under 400 characters.

Use:
- S:
- B:
- A:
- R:

---

# Key Decision (Long Form)

Develop a Key Decision summary.

Requirements:
- No markdown H1, H2, etc.
- Use formatting to distinguish sections

Sections:
- Key Decision
- SBAR
- People
- Timeline

Guidelines:

Key Decision:
- Approximately 50 words

SBAR:
- Single paragraph under 400 characters

People:
Group participants by:
- Decider(s)
- Consulted
- Communicators

Timeline:
Use:
mm/dd: 8 word summary of event

---

# Email - Follow-up / Notes

Write an email opener using this template:

Greetings,

Thank you for your participation in the <insert meeting name>.

Please review key decisions and action items, let us know if anything was missed or misinterpreted: send any edits or corrections to <name> at <email>

---

# Next Meeting Agenda

Create an agenda using the structure:

## Housekeeping

## Open Items

Create a table with columns:

- Owner
- Item
- Context
- Status

Context must be written as an SBAR under 400 characters:

- S:
- B:
- A:
- R:

## New Business
