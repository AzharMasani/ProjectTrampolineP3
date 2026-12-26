# Room Availability Calendar

**Author:** @amaar-a1
**Date:** 2026-12-26
**Status:** Proposed

## Summary
An interactive calendar that shows when each room is available, booked, or outside of booking hours, using a color-coded linear timeline.

## Problem
Without a single visual view of every room's schedule, it is harder to see which rooms are free at a given time, compare rooms, or spot open time slots.

## Proposal
Show room availability on a linear timeline, with time running from left to right.

### Color key
- **Green:** the room is available
- **Red:** the room is booked
- **Black:** outside of the booking time

### Layout options
- **Option A: One combined calendar.** Every room appears on the same timeline, and each row is a room. This makes it easy to compare rooms at a glance.
- **Option B: One tab per room.** Users switch tabs to choose a room and see a linear timeline for just that room.

### Possible added features
- **Setup and cleanup time:** show the time needed before and after each event in its own color.
- **Waitlist:** let people join a waitlist for a booked time and get notified if it opens up.
- **Room usage view:** show staff which rooms and times are busiest and which are often empty.

### Related idea
This could work alongside the Event Request Triage System proposed by `aizapizza123`. That system checks requested dates and times against a sample master calendar, and this calendar could show the same availability visually.

## Open questions
- Which layout is better: one combined calendar or a tab for each room?
- What are the booking hours, and do they differ by room or by day?
- Who will use the calendar: staff only, or also people requesting a room?
- Where will the room and booking data come from?
- What should happen when someone clicks a time slot?
