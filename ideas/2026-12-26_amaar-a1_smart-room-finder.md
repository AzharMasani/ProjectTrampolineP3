# Smart Room Finder

**Author:** @amaar-a1
**Date:** 2026-12-26
**Status:** Proposed

## Summary
A tool that suggests the best rooms for an event based on its date, time, guest count, and needs. If nothing fits, it suggests the closest alternatives.

## Problem
People requesting a space may not know which rooms are large enough, have the right equipment, or are free at the time they want. Choosing an unsuitable room can lead to extra back-and-forth with staff.

## Proposal

### 1. Enter event details
- Date, start time, and end time
- Expected number of guests
- Seating style, such as rows, tables, or open space
- Needs, such as a stage, projector, or kitchen

### 2. See matching rooms
The tool leaves out rooms that are too small, already booked, or missing something required. It ranks the rest by how well they fit and gives a short reason for each, such as "Fits 100 guests, has a projector, and is free from 2 to 5 PM."

### 3. Get alternatives
If no room fits, the tool suggests the closest options, such as:
- The same room at a different time
- A different room that meets most of the needs, with anything missing clearly listed

### Example
Someone needs a room for 80 guests on Saturday from 2 to 5 PM, with a projector. The tool suggests two rooms that fit. If both were booked, it would show the nearest open times instead.

### Related ideas
- **Room Availability Calendar** (`amaar-a1`): could show the suggested rooms and their open times.
- **Event Request Triage System** (`aizapizza123`): could receive the request once someone picks a room. Staff would still review it and make the final booking decision.

The prototype would use sample room and booking data.

## Open questions
- What details do we need for each room, such as capacity, equipment, and seating styles?
- Which needs should be required, and which should be nice to have?
- How should rooms be ranked when several fit?
- Should this be for the public, staff, or both?
- Should it be a separate tool or part of the calendar?
