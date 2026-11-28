# Vibe Coding Prompt Library

Copy-paste prompts for building full-stack apps and websites by chatting with an AI app builder. Each prompt follows the same shape: who it is for, what it must do, what data it stores, and what "done" looks like.

Written for [Greta.sh](https://greta.sh), where you build and launch full-stack apps and self-growing websites by chatting. The prompts work in any AI builder.

## How to write a good build prompt
1. **Who and why.** One line on the user and the problem.
2. **Core flows.** 3 to 5 things a user must be able to do.
3. **Data.** The main records and their fields.
4. **Roles.** Who can see or change what.
5. **Done.** How you will check it works.

Build the smallest working version first, then add one feature per message.

## Prompts

### Client portal for a small agency
> Build a client portal for a small marketing agency. Clients log in to see their projects, upload files, and approve or comment on deliverables. Agency staff create projects, upload deliverables and see every comment. Data: clients, projects, deliverables (file, status: draft, in review, approved), comments. Roles: admin, staff, client (sees only their own projects). Done when a client can approve a deliverable and staff see the status change.

### Booking site for a local service
> Build a booking website for a taxi service. Visitors pick pickup, drop-off, date and time, see a fare estimate and book with name and phone. The owner sees all bookings in a dashboard, can confirm or cancel, and gets an email for each new booking. Done when a test booking appears in the dashboard and the email arrives.

### Internal CRM
> Build a simple CRM for a 5-person sales team. Contacts, companies and deals with stages (lead, qualified, proposal, won, lost). Kanban board for deals, notes on every record, and a weekly summary of deals moved. Done when I can drag a deal to "won" and see it in the weekly summary.

### Fitness coaching app
> Build an app for an online fitness coach. Clients see their weekly workout plan, log sets and reps, and message the coach. The coach builds plans from an exercise library and sees each client's progress chart. Done when a logged workout shows up on the coach's chart.

### Landing page that grows
> Build a landing page for an AI note-taking app: hero with one clear promise, three benefits, pricing (free and $10/month), FAQ and a waitlist form. Then plan a blog with ten articles answering questions buyers search before choosing a note-taking app.

## Follow-up prompts that save time
- "List every page and API route you created, and what each one does."
- "Add input validation and friendly error messages to every form."
- "Make it work on a 375px-wide phone screen."
- "Seed the database with realistic sample data so I can demo it."

## Contributing
Pull requests with prompts you have actually built from are welcome.

---
Maintained by Shubham Nigam, Founder of [Greta.sh](https://greta.sh). Instagram [@rich.explorer_](https://www.instagram.com/rich.explorer_/) · X [@richexplorer_](https://x.com/richexplorer_)
