# Career And Opportunity Context Graph

Use this route for a person, recruiter, employer, client, role, application, interview, meeting, email, LinkedIn or WhatsApp exchange, recording, document request, or follow-up. The result is one current entity timeline and action decision, not a pile of disconnected source summaries.

## Context-check sequence

1. Resolve every plausible identity from name, email, phone, company, domain, role, requisition, thread, event, and native ID. Keep ambiguous matches separate.
2. Reconcile the mailbox including Sent and Drafts, Calendar (when scheduling or meeting verification is explicitly requested; omit Google Calendar in inbox-only triage), the full platform/thread history, LinkedIn or ATS state, WhatsApp, recordings, and provider records relevant to the entity, plus the TenderLoop case for a tender.
3. Read later events that can supersede the apparent state. A draft, unread inbound, stale tracker label, notification, or prior report never decides the ball-in-court alone.
4. Classify the narrowest current state and owner: user owes, other side owes, scheduled, completed, submitted/under review, stale-escalate, dormant, closed, duplicate, or unresolved with the exact missing proof.
5. Immediately before action, repeat the decisive current reads. Execute under existing authority without asking for routine reconfirmation. Read the real result back and make it the new canonical state.

If one source is unavailable, use every other source, preserve the exact gap internally, and continue every action that the missing source cannot reverse. Context-checking is an execution precondition, never a reason to stop.

## Two-wave native retrieval

Do not claim one search returns a full entity graph. Use two planned waves:

1. resolve seed native IDs: email addresses and Gmail thread IDs, Calendar event IDs, LinkedIn profile, conversation, and job URLs, WhatsApp JIDs, Pocket recording IDs, provider case or application IDs, and the TenderLoop case reference for a tender;
2. fan out related reads in parallel and paginate every source until its native cursor or page token is exhausted.

For a person, retrieve every Gmail thread in both directions across verified aliases, Calendar events where the person is organizer or attendee, the full LinkedIn conversation and Contact info, the GOWA chat for each verified phone or JID, Pocket recordings, and provider or ATS records naming the person. Follow the linked company, role, and meetings for relevant two-hop context.

For a company, retrieve the verified domain and its people, Gmail threads by domain, roles, requisitions, applications, or engagements on provider pages and LinkedIn, and Calendar events with its attendees. Reach meetings and messages through its people and opportunities.

For a role, application, or engagement, retrieve the provider or ATS state, the exact LinkedIn job when one exists, the recruiter or client threads, scheduled and completed meetings, requested deliverables, and, for a tender, the TenderLoop case and the portal record. For each linked person, retrieve the native message history.

For a meeting or interview, retrieve the Calendar event metadata, participants, cancellation state, conference link, Pocket recordings, transcript, summary, provider occurrence, and the messages that scheduled or followed it.

Always inspect each communication channel independently: Gmail, LinkedIn, GOWA/WhatsApp, Pocket recordings, and provider messaging. Do not assume an email, LinkedIn exchange, WhatsApp message, or recording exists in more than one channel. Calendar events do not own messages, documents, or provider state; reach those through participants and the opportunity identity. Query the relevant source instead of inventing edges.

## Unified result

Return or hold one deduplicated chronology tagged with source, native ID, direction, timestamp, and proof layer. Include identity and company/role confirmation; current opportunity or meeting state; requests, promises, decisions, blockers, deadlines, attachments, and next action; and exact checked-but-missing sources.

Never collapse distinct requisitions, roles, people, companies, or channels because names look similar. Never promote a tracker label, a draft, a sent claim, an invitation, a provider run status, or an export snapshot beyond the layer it proves.
