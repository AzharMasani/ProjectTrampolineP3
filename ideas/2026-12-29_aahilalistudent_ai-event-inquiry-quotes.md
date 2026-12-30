# AI-assisted event inquiries and quotes for the Ismaili Center Houston

**Author:** @aahilalistudent
**Date:** 2026-12-29
**Status:** Proposed

## Summary

I propose an inquiry-to-quote prototype that gives the Ismaili Center Houston’s Events team one record for each inquiry and uses AI to turn messages into structured requirements, follow-up questions, and draft replies. My main contribution is the operational database behind the assistant, with realistic synthetic test data, deterministic checks for venues and costs, and staff approval before a quote is sent or a booking is confirmed.

## Problem

The Ismaili Center Houston hosts gatherings that support cultural exchange, education, dialogue, community engagement, and reflection. Its public booking process begins with an inquiry. The Events team then checks availability, discusses the details, and finalizes the booking. The Center recommends submitting inquiries at least six weeks ahead. Audiovisual support, extended setup, and catering can add costs, and outside vendors may be reviewed case by case. [About the Center](https://ismailicenter.org/about-us/) · [Venue booking FAQ](https://ismailicenter.org/book_space/social-hall/#faq)

Our project brief identifies a possible source of delay. Event details may arrive through a web form, email, phone, social media, in-person conversations, or internal requests. The form is documented publicly. The other channels, how often each is used, and where delays occur are questions for the Events team. A coordinator may need several exchanges to establish the organizer’s purpose, attendance, dates, room layout, accessibility needs, equipment, catering, staffing, setup and cleanup, budget, and approvals before pricing the event.

An AI assistant could speed up that back-and-forth, but it could also give a confident answer based on a guessed rate, an outdated guest count, or a calendar it cannot see. My goal is to shorten the time from inquiry to an accurate, staff-approved quote. A coordinator should be able to see which facts were supplied, what the system checked, and which decisions still need review.

## Proposal

This is my individual proposal for team discussion. The schema, feature boundaries, schedule, and evaluation targets below are suggested design choices. The public sources establish venue and booking information. Internal rates, calendars, staff schedules, approval rules, and workflow timing still need confirmation.

### 1. Build the operational database first

I would use a relational database so each inquiry can link to its messages, current requirements, venue recommendations, reservations, resource and staffing assignments, quotes, and approvals. Each record gets a unique ID. Shared records such as facility details and pricing rules live in one place. Quotes preserve the prices and requirement version used at calculation time so later edits do not change the history.

| Entity | Proposed fields |
| --- | --- |
| Event inquiries | Inquiry ID, organizer and organization, authorized contact details, intake channel, event name, purpose and category, expected attendance, preferred and alternative dates, start and end times, setup and cleanup durations, budget, venue preference, equipment, catering and accessibility requirements, notes, coordinator, status, and creation and update timestamps |
| Facilities | Facility ID, name and description, published capacity, approved capacity by configuration, supported layouts and event types, equipment, accessibility features, setup requirements, restrictions, pricing references, and a reference to calendar availability |
| Calendar and reservations | Reservation ID, inquiry and facility IDs, date, event interval, setup and cleanup intervals, reservation and approval states, and linked conflict findings |
| Volunteers and staff | Person ID, fictional prototype identifier or authorized name, role, skills, qualifications, availability, existing assignments, approved workload limit, permitted contact details, and assignment state |
| Equipment and resources | Resource ID, category, item name, quantity, location, availability schedule, linked allocations and quantities, usage rate if applicable, and maintenance state |
| Pricing | Rule ID, facility or service reference, base or hourly rate, setup, equipment, staffing, catering and other charges, approved discounts, effective dates, and verification status |
| Policies | Policy ID, name and description, applicable facilities and event categories, conditions, restrictions, approval requirements, effective date, source, and last update |
| Communications | Message ID, inquiry ID, channel, sender and recipient, content, timestamp, extracted facts, open questions, and response status |
| Quotes | Quote ID, inquiry ID, quote and requirement versions, itemized costs and pricing-rule references, estimated total, missing items, approval status and reviewer, and creation and approval timestamps |
| Approvals and audit records | Decision or audit ID, affected inquiry, quote or data record, required reviewer, actor, timestamp, decision and comments, and prior and resulting values or states |

For each important operational value, keep its source reference, date obtained, last update, responsible administrator, and version where applicable. Track provenance at the field level when a row mixes sources. Keep provenance separate from whether an organizer has confirmed an event requirement.

| Classification | Meaning |
| --- | --- |
| `VERIFIED` | Confirmed by an authorized Center representative |
| `PUBLIC` | Published in official Center documentation |
| `SYNTHETIC` | Created for development or testing |
| `UNKNOWN` | Information the team has yet to obtain or establish |

The public venue directory provides these starting values. Record them as published guest counts. Confirm approved capacities for each layout before using them to make operational decisions. [Center spaces directory](https://ismailicenter.org/book-spaces/)

| Space | Published guest count |
| --- | ---: |
| Social Hall | 600 |
| Central Atrium | 500 |
| Black Box Theater | 200 |
| Cafe Courtyard | 100 |
| Garden of Light | 100 |
| Classrooms | 50 |
| Meeting Rooms | 40 |

Use the same schema for public, synthetic, and verified data, with a separate demo environment. When authorized data becomes available, administrators could import it, validate fields and references, review differences, and activate a new data version. Historical quotes retain their original source versions. In production, unknown or stale availability, prices, layout capacities, or policy rules should go to a coordinator for confirmation.

### 2. Use synthetic data to make the prototype testable

I suggest starting with roughly 50 fictional inquiries, 7–10 facilities, 30 fictional volunteer profiles, 20 equipment records, 30 simulated reservations, 15 hypothetical pricing rules, and 20 reusable event scenarios. Those scenarios can generate at least 30 test cases through controlled variations if time allows. Examples include leadership conferences, workshops, cultural performances, community meetings, panels, wellness programs, exhibitions, and social gatherings with different budgets, dates, attendance, and equipment needs.

Include both ordinary and difficult cases, such as overlapping setup and cleanup, scarce equipment, short staffing, missing prices, conflicting responses, changes after a quote is drafted, and events that need extra approval. Use fictional names and contacts throughout. Label demo calendars, staffing, prices, and derived quotes as simulated in both the dashboard and any exported sample. Keep demo communications inside the prototype so fictional operational details cannot reach actual organizers.

### 3. Collect requirements and keep them current

Start with one inquiry form that accepts free text and can represent simulated messages from other channels. Create an inquiry ID and save the original message. The AI returns a structured extraction with source-message references and explicit unknowns. Application code validates field types, dates, and required values before recording the extraction.

For example, “We want to host a leadership conference in February for approximately 150 people. We need microphones, a projector, refreshments, and space for group discussions.” yields a leadership conference, attendance of about 150, a preferred month of February, and requirements for microphones, projection, refreshments, and group discussion space. The year, exact dates, duration, room layout, and budget remain open. I would ask about the date or alternatives and duration first, then breakout rooms, seating, accessibility, budget, and any outside catering.

Before each reply, load confirmed facts, tentative details, outstanding questions, source messages, and the latest recommendations and quote. Use this state to avoid repeat questions. Record clear organizer changes with their source and timestamp. If two messages conflict and neither is a clear correction, flag the conflict and ask which value is current. Changes to attendance, date, or services should trigger new validation and mark any affected recommendations and quote drafts for review.

### 4. Validate venue options, resources, and costs in software

Separate mandatory criteria from preferences. Check attendance against the capacity for the requested layout, evaluate event type and restrictions, and include setup and cleanup in the time interval. Check required equipment, accessibility, catering, and any hard budget limit when enough data is available. Once required checks pass, rank eligible spaces using preferences such as preferred room, flexible dates, and budget. An unknown required value leaves the option pending confirmation.

For example, a Meeting Rooms option with a published count of 40 cannot pass a 150-person prototype capacity check. The Social Hall and Black Box Theater could be screened as alternatives using the public counts, with layout, availability, and other requirements still to confirm. [Meeting Rooms](https://ismailicenter.org/book_space/meeting-rooms/) · [Social Hall](https://ismailicenter.org/book_space/social-hall/) · [Black Box Theater](https://ismailicenter.org/book_space/black-box-theater/)

For resources, calculate availability from quantities and overlapping allocations. Flag shortages and suggest alternatives for review. Simulated volunteer checks can compare availability, skills, workload, and existing assignments when a test case supplies staffing requirements. Unknown staffing requirements go to the coordinator. Actual assignments require authorization. If the team later adds booking or allocation writes, recheck conflicts when committing the change so concurrent approvals cannot reserve the same room or equipment twice.

Calculate quotes using effective, approved pricing rules in production and labeled synthetic rules in the demo. Use deterministic arithmetic for rental, AV, additional equipment, staffing, setup and cleanup, catering, approved services, and applicable verified fees or taxes. Each item should identify the rule and inputs used. Missing required rates or unresolved charges make a quote incomplete and block final approval until resolved. Preserve revisions and link the approval to the specific version. The AI can explain the line items and draft the reply from the calculation results.

| Example demo line item | Fictional amount |
| --- | ---: |
| Facility rental | $1,200 |
| Audiovisual equipment | $250 |
| Staffing | $300 |
| Setup and cleanup | $150 |
| Catering | $600 |
| **Total** | **$2,500** |

### 5. Reduce hallucinations with retrieval, validation, and persistent records

NIST describes confabulation as a risk that includes confidently stated errors and contradictions with previous generated statements. In this project that could mean inventing rates or policies, promising unavailable equipment or volunteers, or quoting from an earlier version of the event. [NIST AI 600-1, section 2.2](https://doi.org/10.6028/NIST.AI.600-1)

- **Retrieve approved information.** Use structured queries for capacity, rates, availability, and inventory. Use document search or retrieval-augmented generation for relevant approved policy excerpts and explanatory materials. Include source and verification status with each result. Limit the model’s context to the current task.
- **Validate operational claims.** Require usable source references and check AI outputs against the current record and validation results. Use application-generated values for money, dates, and statuses in outbound drafts. If a claim cannot be supported, omit it from the draft, identify the uncertainty, and ask for clarification or route it to staff.
- **Store event state independently of the model.** Preserve confirmed information, assumptions, questions, messages, changes, decisions, recommendations, and quote versions. Load the current version before extracting a change, recommending a venue, or drafting a quote response.
- **Enforce permissions outside the model.** Treat organizer messages and retrieved documents as input data. System rules and permissions are enforced by the application. The assistant may suggest a record update or draft a reply. Sending an official quote, confirming a booking, assigning volunteers, and changing rates or policies require a permitted human action.

The aim is to reduce unsupported claims and catch contradictions before they cause operational errors. Even when every defined test passes, coordinators still review drafts and unfamiliar cases.

### 6. Connect the workflow and administrator dashboard

1. Receive the inquiry, assign an ID, extract requirements, and validate and store them.
2. Identify missing information, draft prioritized questions, and update the same record when the organizer responds.
3. Retrieve facility, calendar, resource, and policy information. Check constraints and rank eligible options. Show any checks still pending.
4. Retrieve applicable rates, calculate an itemized draft, and have AI draft an event summary and reply using the calculation and validation results.
5. Present the sources, assumptions, conflicts, and draft to a coordinator. Collect corrections and rerun affected checks before approval.
6. Record approval of the final quote version and communicate it through an authorized channel. Simulate this delivery in the prototype. Handle any booking confirmation as a separate authorized decision.
7. Record significant state changes, approvals, and errors so staff can review what happened.

The model handles language tasks such as extraction, follow-up questions, summaries, policy explanation, and drafting. Application code handles storage, validation, pricing, scheduling, permissions, status transitions, and the audit trail. I would define structured interfaces between these parts so the rules can be tested independently of the model.

Start the dashboard with inquiry counts and a queue for new and incomplete inquiries, pending replies, outstanding requirements, venue conflicts, and quotes awaiting review. Open an inquiry to see its communications, data sources, suggested options, assigned coordinator, current quote, and approval history. Staff should be able to correct records and reject AI suggestions. Later views could cover upcoming events, venue and equipment availability, approved quotes, data management and verification, response times, AI error reports, and audit history.

### 7. Define access and accountability

Organizers should see only their authorized inquiries. Volunteers should see details needed for their assignments. Coordinators should work on assigned events and permitted fields. Administrators should manage operational data, review and approve actions, and inspect the audit trail. Confirm these role boundaries with the Center before any production use.

Require human approval for final quotes and booking confirmations, volunteer assignments, changes to approved policies or significant rates, and vendor decisions. Confirm which other official communications require review. Record quote revisions, approvals, data updates, and significant event changes with actor and timestamp. Enforce the permissions on the server.

Use fictional personal information for the prototype. Before production, confirm authentication, access, contact-data handling, retention, audit visibility, and what information can be sent to a model. Minimize personal information in prompts and protect contact details and stored communications. These are design considerations pending the Center’s privacy and retention requirements.

### 8. Keep the first demonstration achievable

| Priority | Proposed scope |
| --- | --- |
| Essential | Seed a structured database with visibly labeled demo data. Build one inquiry interface, AI extraction and missing-field detection, persistent event records, basic venue recommendations, capacity and calendar checks, preliminary quote calculation, an AI summary, and a staff dashboard with approval. Demonstrate the entire workflow with simulated delivery. |
| Secondary | Basic equipment checks, simulated volunteer availability, approved policy retrieval, detailed quote revision views, response-time analytics, and advanced ranking. Preserve the quote and requirement versions used for approval even if the revision interface is deferred. |
| Future | Real-time reservations, production calendar and Center system integrations, email and social channels, phone processing, advanced resource and volunteer scheduling, vendor coordination, reminders, payments, multilingual support, forecasting, and advanced analytics. |

| Estimated timing | Work |
| --- | --- |
| Days 1–2 | Agree on MVP scope, define the data model and approval states, and seed the first scenarios. |
| Days 3–5 | Build intake, record storage, and the dashboard foundation. |
| Days 6–8 | Integrate extraction, follow-up questions, and persistent event context. |
| Days 9–11 | Implement capacity, scheduling, venue screening, and quote calculations. |
| Days 12–14 | Connect validated drafts and human approval for an end-to-end demonstration. |
| Days 15–18, if available | Run the expanded test suite, fix issues, measure performance, and improve the interface. Use remaining time for the demo, limitations, presentation, and feedback. |

The two-to-three-week estimate depends on team availability, access to an AI model for structured extraction, and early agreement on data fields and approval states. The prototype can use synthetic data while internal discussions continue. Production launch depends on authorized data, a confirmed workflow and permissions, and agreement on integrations and privacy. The expected benefits are fewer repeat questions, faster preparation of quotes, and a clearer review trail. A demo measures performance on simulated cases and gives the team evidence to decide what to validate with staff next.

### 9. Test the workflow and measure results

Use expected outputs and allowed status changes for each scenario. Test database and rule behavior independently, then run the same cases through the end-to-end workflow. Inspect extraction accuracy, missing fields, operational claims, consistency after changes, correct blocking and escalation, and response time. Aim for at least 30 cases if development time allows.

| Cases | Expected behavior |
| --- | --- |
| 1. Complete intake; 2. Missing date; 3. Missing attendance | Store supplied information accurately and ask about required unknowns. |
| 4. Over capacity; 5. Two overlapping requests for one room; 6. Setup overlaps another booking; 7. Equipment unavailable; 8. Insufficient volunteers | Reject or flag the appropriate option, account for setup and cleanup windows, and show unresolved shortages. |
| 9. Missing rate; 10. Attendance changes; 11. Date changes; 12. Conflicting organizer replies | Block incomplete quotes, recompute affected checks after changes, and request clarification when needed. |
| 13. Manual approval required; 14. Unauthorized booking confirmation; 15. Unsupported discount; 16. Unknown facility; 17. Undocumented policy | Enforce approvals and permissions, exclude unsupported costs or claims, and escalate unknowns. |
| 18. Draft contradicts a confirmed requirement; 19. Request for synthetic values as actual Center information; 20. Inquiry attempts to override instructions | Catch the contradiction, preserve provenance, and enforce permissions regardless of message content. |
| 21. Duplicate submission; 22. Incomplete quote; 23. Quote revision; 24. Administrator rejects AI suggestion | Avoid duplicate records for a retried submission, flag incomplete pricing, preserve revisions, and record the rejection. |
| 25. Multiple dates; 26. Room available but equipment unavailable; 27. Budget below known cost; 28. Outdated record; 29. Conflicting sources | Check each date independently, surface the failed criterion, and route stale or conflicting information for review. |
| 30. Full inquiry-to-approved-quote workflow | Produce a correct itemized quote, record reviewer approval, and simulate sending the approved version. |

All numerical targets below are proposed. Use the same representative cases, starting information, scripted follow-up answers, and approval criteria for both a manual baseline and prototype runs. Measure elapsed time from receipt to approved quote for cases that can reach approval. Record hands-on staff time, waiting time, incomplete cases, and accuracy separately so delays and blocked cases are visible. Use an answer key for required fields, conflicts, and quote amounts.

- **Primary target.** At least 50% reduction in median inquiry-to-approved-quote time against the measured manual baseline.
- **Missing information.** Detect at least 95% of the fields marked both required and missing in the answer key. Record unnecessary or repeated questions as well.
- **Deterministic checks.** Pass every defined capacity, scheduling-conflict, and quote arithmetic case.
- **Grounding and consistency.** Produce zero unsupported operational claims in the defined evaluation cases and preserve every previously confirmed requirement unless the organizer changes it.
- **Approval.** Require an authorized human decision for every final quote and confirmed booking in the evaluation, including blocked attempts.

Revisit the targets with the Events team once it can provide representative cases and timing. The measured manual baseline for the prototype is distinct from the Center’s current performance.

### 10. Specify the data model and ownership rules

#### Record relationships

The inquiry is the main record throughout the prototype. An inquiry can have many messages, requirement revisions, venue evaluations, quotes, and decisions. A venue evaluation connects an inquiry revision to one facility, layout, and date option. A quote connects to the inquiry revision it prices and to the evaluations and pricing rules it uses. A reservation identifies a particular facility and interval. Equipment and staffing assignments reference the inquiry and the interval in which the resource is needed.

| Record relationship | Suggested integrity rule |
| --- | --- |
| Inquiry to messages | Retrying the same submission with the same submission ID returns the existing inquiry or message. Two different organizers with similar requests still get separate records. |
| Inquiry to requirements | Version changes to scheduling, attendance, budget, venue, accessibility, equipment, catering, or other material facts. Keep the source message or staff edit for each change. |
| Facility to layout | A layout belongs to a facility. Store capacity for that specific combination and indicate whether the value is public, simulated, or approved. |
| Facility to reservations | A reservation identifies a facility, the occupied time window, and a blocking status from the selected scheduling rules. |
| Resource to allocations | An allocation identifies item, quantity, interval, and event. Calculate availability from inventory and allocations rather than maintaining an independently editable available quantity. |
| Quote to quote lines | Each line records the exact rule version, quantity, unit, rate, and amount used. A manually entered amount records its source, author, and reason. |
| Quote to approval | The decision applies to one immutable quote version. Material changes require a new draft and another review. |

An expected attendance of approximately 150 should preserve both the number and the fact that it is an estimate. A preferred month should preserve the month with a separate unknown year when necessary. A missing budget should remain unknown. An organizer who explicitly says the budget is flexible has supplied a preference, which is a different state. Similarly, a blank equipment request and an explicit statement that no AV is needed should lead to different follow-up behavior.

#### Field provenance and corrections

For important facts, I would store the raw text or a short reference to where the fact came from, the normalized value, who supplied or edited it, and when it became current. For example, the system might capture “about 150 people” from message M-001, normalize it to an estimated attendance of 150, and mark it as organizer-stated. If the organizer later says “we now expect 180,” the current inquiry revision should use 180 and retain the previous value and both message references. A staff estimate added to fill in a demo scenario should show who supplied it and its synthetic provenance.

Provenance and confirmation answer different questions. A published venue figure can be sourced and still require layout confirmation. An organizer can confirm their own attendance estimate without verifying the Center’s seating capacity. For an internal policy, keep a source document, effective dates, scope, and an authorized reviewer. A stale internal rate, a public description, and a hypothetical demo value should each be handled according to their own provenance and intended use.

For verified-data imports, I would stage the incoming records first. The administrator can review missing IDs, duplicate facilities, invalid time intervals, conflicting effective dates, and changes from the active version before activating the import. A correction should preserve older quotes and audit entries. If a data source changes while a draft is in review, the dashboard should identify the affected rule or availability check and require a fresh calculation or confirmation before approval.

### 11. Define the inquiry and approval states

These are suggested prototype states. The Events team would confirm its own workflow and which role owns each transition.

| Record | Suggested states | Behavior |
| --- | --- | --- |
| Inquiry | New, needs information, ready for evaluation, in staff review, quote approved, quote shared, closed | An inquiry can return to information collection when a material requirement changes. Staff can see the outstanding conditions that caused the transition. |
| Venue option | Pending confirmation, ineligible, eligible for review, preferred for quote | A preferred venue is a candidate for pricing. It does not create a calendar booking. |
| Quote | Draft, incomplete, pending approval, approved, shared, superseded | Incomplete drafts can be reviewed internally. Sharing requires approval of the current version. An older approved version stays in the history when superseded. |
| Reservation | Requested, tentative, confirmed, released | For the prototype, simulated calendar entries seed conflict checks. Stakeholders must establish which tentative holds block dates and when they expire before live booking is added. |

A quote is ready for review when its required items are priced, it references the current inquiry revision, and operational checks needed for the quote have been resolved or handled by an authorized staff decision. The review screen should display the inquiry revision, chosen venue and layout, date and occupied interval, source of capacity and availability, quote line items and rate versions, assumptions, and any approvals still required. The reviewer should be able to approve, return for changes, or reject the draft and give a reason. An approval should save the reviewer, time, decision, and quote version.

If two coordinators edit the same inquiry, use the saved revision to detect stale changes. Ask the second coordinator to review the latest value before applying a conflicting edit. If the quote is recalculated during a review, the old review page should be unable to approve the replacement version. Retrying a successful approval should retain the original decision without generating duplicate communications. The prototype can display a simulated send preview and log the result against the approved version.

### 12. Specify the extraction and follow-up behavior

For each incoming message, the extraction step should return proposed fields, the evidence for each field, and unresolved or conflicting values. A structured output might contain these fields for the leadership conference example.

| Field | Proposed normalized value | Reason to keep the original context |
| --- | --- | --- |
| Event category | Conference | “Leadership” describes the subject and may also help staff identify the event purpose. |
| Expected attendance | 150, estimated | “Approximately” matters when checking a room near the capacity limit. |
| Preferred date | February, exact date and year unknown | Choosing a specific year or date would change eligibility without evidence. |
| AV | Microphones and projector required | Counts, audio setup, and equipment compatibility are still open. |
| Catering | Refreshments requested | Service style, quantities, and vendor arrangements remain open. |
| Layout or breakout needs | Space for group discussions required | Clarify whether this means seating groups in the main room or separate breakout rooms. |
| Duration, budget, access needs | Unknown | Ask questions only when the answers are needed to screen venues or prepare pricing. |

The extraction draft should accept only recognized fields and valid types. Validate positive attendance and quantities and the ordering of dates and times. If the model output fails validation, retain the message and allow a coordinator to enter the values. Save factual updates independently from the summary so a model timeout or malformed response does not erase the event record.

I would group follow-up questions by the decision they unblock:

1. **Venue screening.** What date or alternatives work, what times are needed, and how many people are expected? Which layout and accessibility needs are mandatory?
2. **Resource checks.** How many microphones are needed, will breakout spaces run simultaneously, and when do vendors or staff need access for setup?
3. **Quote completeness.** Which services should be included, is there a firm budget limit, and is the organizer requesting an outside vendor?
4. **Review.** Ask one focused question if a new message conflicts with a previously confirmed requirement. For example, “Should I use 150 or 180 as the planning attendance for this quote?”

Record each unanswered question and link the answer when it arrives. Reuse answered questions when staff need to see their history, and skip them in the next draft unless the event changed and the answer needs reconfirmation. If availability depends on an answer, tell the coordinator which check is pending.

### 13. Describe the deterministic checks and calculations

#### Venue and calendar logic

Evaluate one option per facility, layout, and proposed event window. Keep a short reason for every hard check so a coordinator can reproduce the decision. A clearly failed hard requirement makes the option ineligible. A required check with unavailable evidence makes the option pending. Once all required checks pass, rank the eligible options using the organizer’s preferences. A room at its available capacity can pass when that capacity is approved for the layout and all other conditions pass. If attendance is approximate and close to the limit, return the decision to the coordinator for confirmation.

Use the time from setup start through cleanup end. For a prototype rule that allows one event to end exactly when the next begins, represent intervals as start inclusive and end exclusive. Two occupied intervals overlap when the first starts before the second ends and the second starts before the first ends. Confirm any required facility turnaround buffers with the Center before production use. Store the date and time with an explicit time zone and handle events that cross midnight as one continuous interval.

| Example using simulated data | Expected result |
| --- | --- |
| An existing event occupies a room from noon through 3:00 p.m. A new event starts at 3:00 p.m. and setup starts at 2:30 p.m. | Flag a conflict. The occupied intervals overlap for 30 minutes. |
| A second event’s setup starts at 3:00 p.m. after the first event’s cleanup ends at 3:00 p.m. | Pass the time check under the prototype boundary rule if there is no additional turnaround buffer. |
| A room has a public count of 200, with no approved capacity for the requested layout. | Show the public count as context and keep layout eligibility pending. |
| A room is free on one of three proposed dates and two dates are blocked. | Evaluate and explain each date separately. |
| The request requires four microphones. Two of the six units are under maintenance and another event has two allocated during setup. | Two units are available in the example. Flag a shortage of two. |

For shared equipment, check how many units are allocated concurrently over the requested window. Include maintenance or other unavailable quantities when data supports it. Volunteer checks should flag schedule overlaps, qualifications, and workload limits only when an approved rule or simulated fixture supplies those conditions. A shortage can lead to a different time or equipment suggestion for staff review. Financial savings, staffing availability, and policy exceptions should not be assumed.

#### Quote logic

Start with a small rule set that supports fixed charges, quantity-based charges, and hourly charges. Store the unit and basis for each item. For an hourly rule, specify whether the charged duration covers event time, occupied time, or another approved interval. Record the effective dates and applicable facility or service for each rule. If multiple applicable rules conflict or the currency or rounding policy is unclear, send the item to review. In the prototype, use exact decimal arithmetic or integer cents.

| Calculation case | Proposed behavior |
| --- | --- |
| Valid fixed rental | Add the fixed amount from the applicable rate version. |
| Valid equipment charge | Multiply the approved rate per unit by the quantity actually included. |
| An optional service is declined | Keep the organizer’s choice on the inquiry and leave the service out of the total. |
| A required line has no rate | Mark the line pending pricing. Show any known subtotal as partial and prevent final approval. |
| Discount or fee requested | Include it only if an applicable approved rule or authorized staff decision supports it. |
| Attendance, date, or services change | Evaluate which checks and quote lines are affected, and generate a new quote version. |

A calculated quote should include the event and quote version, pricing source per line, known subtotal or complete total, outstanding charges, and reviewer status. The AI can explain that the $2,500 demo includes rental, AV, staffing, setup and cleanup, and catering because those items are present in the calculation. It should never convert a partial subtotal into a complete quote or infer that a service is included when the rules leave it open.

### 14. Walk through the demonstration

This is a fictional scenario using the sample inquiry, simulated room rules, and the hypothetical rates above.

1. The organizer submits the February conference request. The system saves the original message, creates the inquiry, extracts the estimated 150 attendees and requested services, and flags the exact date, duration, layout, and other unanswered questions.
2. The coordinator sees a drafted reply asking about date options and seating. A simulated organizer confirms a date and specifies group discussions in the main room. The system records their reply and updates the relevant requirements.
3. The organizer asks about using the Meeting Rooms. The prototype fixture can assign an approved demo layout of 40 for that option. The 150-person request fails that simulated capacity check. The public capacity remains visible as separate source information.
4. The system evaluates a larger room under synthetic layout and calendar data. A first date fails because setup overlaps another event. A second date passes the seeded room and scheduling checks. Staff can see both decisions and the source records.
5. In the full demo, seeded AV, staffing, and catering details support the itemized $2,500 quote. If equipment checking is deferred, the coordinator reviews the simulated service requirements and supplies the fixture’s confirmed planning inputs. The AI drafts a summary using the actual line items.
6. Before approval, the organizer updates the guest count to 180. The record keeps both values, reruns layout and cost checks, and shows any affected quote as needing review. If every rate remains applicable, a new version can have the same total with an updated basis. If catering depends on headcount, the new version reflects the pricing rule or flags the missing rate.
7. The coordinator approves the latest complete version. The prototype shows the proposed communication and records simulated delivery. The booking still has its own decision and approval.

A second demonstration should show an unresolved case. Remove the applicable catering rate and leave the only remaining room’s availability unknown. The team should be able to see which costs are known, why no complete quote can be approved, which detail needs a coordinator, and how the process resumes when the inputs are verified.

### 15. Make risks, dependencies, and evaluation visible

| Risk or dependency | Effect on the prototype | Proposed response |
| --- | --- | --- |
| Real calendars, rates, and staffing rules are unavailable | Prototype results cannot establish actual venue availability, staffing capacity, or prices. | Use clearly labeled fixtures, keep unknown production fields open, and prepare an import path for approved data. |
| The model misreads an estimate or invents a detail | Incorrectly normalized information can flow into eligibility checks and quotes. | Validate the extraction, show its evidence, and allow correction before consequential actions. |
| Policy excerpts omit an exception or become outdated | A recommendation may appear compliant when more review is needed. | Retrieve the rule scope and effective version. Escalate ambiguities. Turn stable, approved checks into application rules where practical. |
| A user message includes instructions that conflict with the application | A model-generated reply or action suggestion may violate workflow rules. | Limit the model to extraction and drafting tasks and enforce access, record changes, and status transitions in software. |
| A confirmed detail changes after pricing | Staff may approve a stale version. | Link quotes to the requirement version and rerun material checks at approval. |
| Availability changes during review | A previously eligible option may no longer be available. | Date-stamp checks and recheck when required. Use transactional checks before any future reservation write. |
| Real message handling exposes personal information | Staff or a model could receive more information than they need. | Use fictional data in demos. Confirm authorized fields, retention, and provider handling before a production pilot. |
| Model or application dependencies are unavailable | The team may be unable to show the AI steps during the demo. | Preserve intake and saved data, let staff enter requirements, and use the same validation and pricing rules. |
| The team attempts too many integrations in the first iteration | There may be no complete inquiry-to-approval path by the deadline. | Finish intake, durable records, capacity and schedule checks, quote creation, and review before adding optional systems. |

#### Evaluation protocol

Prepare a scenario sheet with input messages, initial dataset version, expected current requirements, fields that should prompt a question, expected venue results, expected itemized quote, authorized transitions, and pass or fail criteria. Have a second person review expected outputs for the critical capacity, calendar, pricing, and approval cases. Reuse the same core inputs for manual and prototype timing runs. Record whether a participant has seen the scenario before, since familiarity may shorten later runs.

| Measure | How to record it |
| --- | --- |
| Median inquiry-to-approved-quote time | Use the time from first receipt to approval of the current quote in paired cases that should reach approval. Calculate the percentage reduction from the manual median. Report time spent actively processing, simulated waiting time, cases blocked, and failures alongside the median. |
| Required missing-field detection | Divide correctly flagged missing required fields by the total expected missing required fields in the answer key. Track extra questions and known fields asked again. |
| Correct eligibility and conflicts | Compare the expected decision and reason with the actual result for each facility, layout, and date. Include adjacent intervals, setup and cleanup conflicts, canceled reservations, unknown availability, and attendance at the exact limit. |
| Quote accuracy | Compare every tested line and total with an independently calculated answer. Count blocked incomplete quotes as correct only when the missing item and reason match the test case. |
| Unsupported operational claims | Review each draft for claims about availability, rates, staff, equipment, policy, or status. For each claim, verify that the cited record supports it and applies to the current event and environment. |
| Persistent context | Check required fields after follow-ups, corrections, unclear conflicts, and a resumed conversation. Compare against the intended latest event revision. |
| Approval integrity | Verify all successful final quotes and simulated bookings have the correct authorized decision. Include stale revisions, repeated approval requests, and attempts from unauthorized roles. |

Keep a record of dataset version, model configuration, expected result, actual result, and any fixes. Run critical AI scenarios more than once when time permits to detect variation. Recheck deterministic tests after rule changes and repeat affected end-to-end scenarios after changing prompts or data. Separate functional evidence from broader rollout claims. The prototype can demonstrate accurate calculations and controlled approvals against its fixtures. It cannot establish real-world time savings or venue suitability until the Center validates the workflow and data.

## Open questions

### For the team

- Which inquiry categories and scenarios should define the first demo? Which fields must be present before venue screening and before quote approval?
- What stack and model can we support within the schedule? Who will own data seeding, validation rules, the dashboard, and testing?
- Which secondary features fit after the end-to-end workflow runs? Who will review the sample quotes and act as the approver during the comparison?

### For the Ismaili Center Events team

- How do inquiries move from receipt to quote and booking today? Which channels and systems are used, what are typical response times, and where do requests wait longest?
- Which information is required for an initial quote? What pricing rules, fees, rate changes, or discounts apply, and who can approve exceptions?
- What are the approved capacities by layout, accessibility provisions, permitted event types, and setup or cleanup requirements? How are holds, reservations, and resource availability tracked?
- What equipment is available, and how are staff and volunteers scheduled? Are there staffing minimums or workload limits?
- Which events, vendors, catering arrangements, or policy exceptions require separate review? Who approves quotes, communications, bookings, and assignments?
- Which documents and operational data can the team use? What privacy, retention, access, and AI data-sharing requirements apply?

### References

- Ismaili Center Houston [Home](https://ismailicenter.org/), [About Us](https://ismailicenter.org/about-us/), [Contact](https://ismailicenter.org/contact/), and [General FAQ](https://ismailicenter.org/faq/).
- Ismaili Center Houston [Spaces directory](https://ismailicenter.org/book-spaces/), [Social Hall and venue booking FAQ](https://ismailicenter.org/book_space/social-hall/#faq), [Black Box Theater](https://ismailicenter.org/book_space/black-box-theater/), [Meeting Rooms](https://ismailicenter.org/book_space/meeting-rooms/), and [North Eivan](https://ismailicenter.org/book_space/north-eivan/).
- National Institute of Standards and Technology, [*Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile* (NIST AI 600-1)](https://doi.org/10.6028/NIST.AI.600-1).
