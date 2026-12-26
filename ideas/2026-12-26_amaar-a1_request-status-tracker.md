# Request Status Tracker

**Author:** @amaar-a1
**Date:** 2026-12-26
**Status:** Proposed

## Summary
A simple page where people who submit an event request can see its current status and what they need to do next.

## Problem
After submitting a request, people may not know whether it was received, who needs to act next, or whether information is missing. This can lead to follow-up messages that take staff time to answer.

## Proposal

### 1. Get a private link
After submitting a request, the requester gets a private link to its status page.

### 2. See the current status
- **Received:** the request was submitted
- **Under review:** staff are reviewing it
- **Information needed:** the requester needs to provide something
- **Approved:** staff approved the request
- **Declined:** the request cannot move forward

### 3. Know what to do next
The page shows when the status last changed and the next step. If information is needed, it lists exactly what is missing.

### 4. Get updates
The requester gets a notification when the status changes.

### Example
Someone requests a room for a workshop but forgets to include the guest count. The status changes to "Information needed," and the page asks for the number of guests. Once they add it, the request goes back to "Under review."

### Related ideas
- **Event Request Triage System** (`aizapizza123`): helps staff review and manage requests. This tracker would show requesters a simple version of that progress, without internal staff notes.
- **Smart Room Finder** and **Room Availability Calendar** (`amaar-a1`): help people choose a room and time before they submit a request.

The prototype would use sample requests. Staff would control all status changes and final decisions, except when a requester sends missing information.

## Open questions
- Which statuses should requesters see?
- Should updates be sent by email, text, or both?
- How should status pages be kept private?
- Should requesters be able to edit or cancel a request from this page?
- Should declined requests include a reason or suggest other options?
