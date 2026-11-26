# RippleSync

**One change, every commitment back in sync.**

Team Spectacles · BNMIT · wHACKiest 2026 · Track 1

Yashas P Phatak · Yashwanth Udupa · Thanav PS

## Problem

When one commitment moves, the others do not know. An email that reschedules an exam can break a meeting, a study block and a report deadline, and the user has to find and fix each one by hand.

## Solution

RippleSync is an AI agent concept that:

1. **Watches** Gmail, Calendar and Tasks for changes
2. **Maps** commitments into a dependency graph
3. **Detects** everything a change affects
4. **Re-plans** with ranked, conflict-free options
5. **Acts** only after the user approves, with undo

## Try the prototype

Download [`demo.html`](demo.html) and open it in a browser. No installation is needed.

Click **Receive new email**, **Suggest plans**, **Preview Plan A**, **Review changes**, then **Approve all**.

The prototype runs on **simulated data**. Conflict checking and plan ranking run in the browser by testing 27 combinations. Live app connections and the services below are not built yet.

## Planned architecture

| Layer | Tools |
|---|---|
| Frontend | Next.js, Tailwind, React Flow |
| Backend | Python FastAPI on AWS Lambda |
| AI | Claude on Amazon Bedrock |
| Planner | Google OR-Tools CP-SAT |
| Database | PostgreSQL on Amazon RDS |
| Events and security | EventBridge, SQS, KMS |
| APIs | Gmail, Google Calendar, Google Tasks, ElevenLabs |

**AI proposes, code verifies, the human decides.**

## Presentation

[`Spectacles_Track1.pptx`](Spectacles_Track1.pptx)
