# Expense Splitter 

A full stack web app for splitting shared expenses among hostel friends in the canteen, on a trip or anywhere they deal with payments as a group. Users can create groups, log expenses with equal, exact amount, or percentage splits, track live balances of who owes whom, and get a Settle-Up plan that minimizes(not really but gives less and optimised number of transaction) the total number of payments needed.

**Author:** Rudra (IIT Roorkee, ECE)
**Status:** Proposal for the initial PR. The plan below will be refined as build progresses.

## Scope

**In scope**

- Accounts, groups, and joining a group with an invite code.
- Expenses with equal, exact-amount, and percentage splits, with history, edit, and delete
- Live balances calculated from the recorded expenses and payments
- Settle-Up: a greedy plan that reduces the number of payments, plus recording completed payments
- A mobile-friendly interface, deployed online and tested on real hostel expenses


## Approach

The app has three parts: a React frontend, a FastAPI backend that holds all the business rules, and a PostgreSQL database hosted on Supabase. The frontend collects input and displays results. The backend validates every request, checks group membership, and performs the split and settlement calculations. The database stores the records.


**Design decisions**

1. **Money is stored as integer paise**, which avoids floating-point errors.
2. **Leftover paise are distributed by a fixed rule** (for example, in member order), so the same input always gives the same split and totals always match exactly.
3. **Balances are derived, not stored.** They are computed from expenses, splits, and recorded settlements, so editing or deleting an expense cannot leave them out of sync.
4. **Settle-Up uses a greedy, heap-based algorithm.** It reduces the number of payments but does not always find the true minimum; I will document this limitation.
5. **Authorization lives in the backend.** Every group request is checked against membership, whatever the interface shows.

## Proposed Tech Stack

This is a proposal, not a final decision.

| Layer | Choice | Reason |
|---|---|---|
| Frontend | React + Vite | Forms and live balances change often, and components keep that UI manageable |
| Styling | Plain CSS (Flexbox, Grid, media queries) | Already covered in my fundamentals week, and avoids learning a CSS framework alongside React |
| Backend | FastAPI (Python) | Pydantic validation rejects malformed amounts and split inputs at the API boundary, and auto-generated docs let me test endpoints before the UI exists |
| Database | PostgreSQL on Supabase | Expenses, splits, and members are naturally relational, and transactions let an expense and its splits be saved together or not at all |
| Authentication | Supabase Auth | Avoids hand-rolling password storage; the backend verifies the issued token and handles authorization itself |
| ORM | SQLAlchemy | Maps tables to Python classes and uses parameterized queries |
| Testing | pytest | Split and settlement logic needs thorough tests, including rounding edge cases |
| Deployment (tentative) | Vercel (frontend), Render (backend) | Free tiers and the hosts suggested for the program; to be confirmed |

## Roadmap

### Week 1: Fundamentals (done)

Python through its documentation (about 2-3 days at 3-5 hours a day), Git and GitHub (about 2 hours), HTML and CSS (about 8 hours), and how the web works (about 1 hour).

### Week 2: Database and backend

- Learn SQL and relational design, then design the tables: Users, Groups, Group Members, Expenses, Splits, Settlements
- Set up PostgreSQL on Supabase and connect to it with SQLAlchemy
- Implement and unit-test the three split types and the balance calculation
- Learn FastAPI and build the endpoints for groups, expenses, and balances
- Add signup and login through Supabase Auth, token verification, and group-level access control
- Implement the Settle-Up algorithm and the recording of settlements

**Milestone:** the full flow (sign up, create a group, add an expense, view balances, get a settle-up plan) works through the API's auto-generated docs.

### Week 3: Frontend and first deployment

- Learn the JavaScript needed for the frontend (`fetch`, `async/await`) and React basics
- Build the screens: login and signup, groups, add expense, history with edit and delete, balances, and Settle-Up
- Connect the frontend to the API
- Deploy a first live version, with environment variables and CORS configured

**Milestone:** the complete flow works end to end on a live URL.

### Week 4: Polish, testing, and evaluation readiness

1. Frontend touch-up: mobile layout, loading, error, and empty states, clear validation messages
2. Overall site touch-up: consistent navigation and styling, and edge cases across the flow
3. Real testing with 3-4 friends on actual expenses, then bug fixes
4. Optional stretch features (UPI links, CSV export), only if the core is stable
5. Security and testing pass: access-control tests, database permissions, input validation, XSS and SQL-injection review, and handling of secrets
6. Final README with setup instructions and screenshots, a 2-minute demo video, and a clean repository

**Milestone:** a deployed, working expense splitter that friends actually use, with tested settlement logic.


## Deliverables
- Deployed web app with user accounts, groups, and equal/exact/percentage splits
- Working Settle-Up flow that minimizes payments and records settlements
- Clean GitHub repository with `README.md`, short project notes (tools used, what broke, what you learned), and a 2-minute demo video
