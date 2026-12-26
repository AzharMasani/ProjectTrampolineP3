# Event Request Triage System

**Author:** @aizapizza123  
**Date:** 2026-12-26  
**Status:** Proposed

## Summary

The Event Request Triage System is a staff-facing tool that automatically organizes incoming event inquiries and helps staff determine the appropriate next steps before a booking can move forward.

When someone submits an event inquiry through the Ismaili Center's website, the system extracts important details, checks the request against configured rules, identifies potential issues, and provides staff with a suggested next action. Staff remain responsible for reviewing requests and making final approval and booking decisions.

## Problem

Event inquiries can involve different event types, organizations, audiences, scheduling needs, and approval processes. Reviewing each inquiry requires staff to identify these details, determine whether additional information is needed, and check whether the request requires further review.

Without an organized process, requests may require unnecessary back-and-forth communication or take longer to reach the appropriate staff member. Staff also need a way to recognize which requests require attention first and understand what needs to happen before each request can move forward.

## Proposal

Create an internal Event Request Triage System that receives incoming event inquiries and organizes them into a staff action queue.

### 1. Automatic Information Extraction

When an inquiry is submitted through the website, the system will identify and organize:

- **Event type:** Wedding reception, corporate meeting, community event, partnership event, etc.
- **Event purpose:** What the event is about and what it aims to accomplish.
- **Organization or requester:** Individual, nonprofit, business, community organization, or other group.
- **Intended audience:** Ismaili community members, outside organizations, general public, or a combination.
- **Date and time:** Requested event date, start time, and end time.
- **Expected attendance:** Estimated number of guests.
- **Space requirements:** Requested room, seating arrangement, equipment, and other facilities.
- **Contact information:** Name, email, and other available contact details.

### 2. Filtering and Review Checks

After extracting the information, the system will run the request through several checks:

**Information Completeness**
- Checks whether the event purpose, date, expected attendance, and contact details are provided.
- Flags missing information for staff follow-up.

**Event Category**
- Identifies the type of event being requested.
- Assigns the request to the appropriate category or team.

**Approval Pathway**
- Checks whether the event category requires additional approval under the prototype's configured rules.
- Flags the request for the appropriate review process.

**Scheduling Availability**
- Compares the requested date and time with the sample master calendar.
- Flags possible scheduling conflicts for staff to verify.

**Space Suitability**
- Checks whether the requested space has sufficient capacity and the required facilities.
- Identifies potential space or capacity issues.

**Urgency**
- Considers how soon the requested event date is.
- Helps staff prioritize requests that need earlier attention.

These checks will use configurable sample rules for the prototype. They are not intended to represent the Center's confirmed internal approval policies.

### 3. Suggested Statuses and Next Actions

Based on the results of the checks, the system will assign a suggested status to each request:

- **Missing Information:** Important details are incomplete, so staff may need to contact the requester.
- **Additional Approval Needed:** The request matches a category that requires another level of review under the configured rules.
- **Scheduling Review:** A possible calendar conflict or space issue needs to be checked.
- **Ready for Staff Review:** The required information is available and no initial issues have been flagged.

In addition to assigning a status, the system will generate a recommended next-action summary based on the results.

For example, if a request has missing contact information and requires additional approval, the system could recommend requesting the missing information and forwarding the inquiry for the appropriate approval review.

Staff will be able to review the extracted information, update request statuses, and determine the next action. The system will assist with the initial review but will not make final approval or booking decisions.

### 4. Example Scenario

A nonprofit organization submits a request to host a community education workshop.

The inquiry includes:

- Event purpose: Community education workshop
- Organization: Nonprofit
- Audience: General public
- Expected attendance: 80 people
- Requested date: March 15
- Requested space: Meeting room

The system would:

1. Extract and organize the event details.
2. Check whether required information is missing.
3. Identify the request as an outside-organization event.
4. Apply the prototype's configured approval rule for that category.
5. Check the requested date against the sample calendar.
6. Compare the expected attendance with the meeting room's listed capacity.
7. Generate a suggested status and recommended next action based on the results.

If the request requires additional approval under the configured rules, the system flags it for staff review rather than confirming the booking.

### 5. Main Features

- **Request Dashboard:** Displays incoming requests and their suggested statuses.
- **Automatic Information Extraction:** Organizes details from submitted inquiries.
- **Review and Filtering System:** Checks completeness, event category, approval requirements, urgency, scheduling, and space suitability.
- **Priority Queue:** Helps staff identify requests that need attention sooner.
- **Recommended Next Actions:** Suggests what staff should do based on the request's review results.
- **Request Management:** Allows staff to review requests, update statuses, and track next steps.

## Open questions

- How should requests be categorized and routed to the appropriate teams?
- What information should be required before a request can move forward?
- How should priority levels be determined?
- What approval rules should be included in the prototype?
- How should the system handle requests with multiple issues, such as missing information and scheduling conflicts?
- How should the system distinguish between a possible scheduling conflict and a confirmed conflict?
