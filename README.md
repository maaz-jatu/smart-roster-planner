# Smart Roster Planner

A browser-based monthly roster tool for multi-brand, multi-process support teams. It generates a roster, checks it against coverage rules, flags conflicts, and shows what changes when someone becomes unavailable.

**Live app:** (https://maaz-jatu.github.io/smart-roster-planner/)
**Author:** Mohammed Maaz Jatu · LinkedIn: https://www.linkedin.com/in/maaz-jatu-3a17192b3/

## Run it

No install, no build, no `.env` file (so there is no `.env.example`: the app has no secrets or backend).

1. Download or clone this repo.
2. Double-click `index.html`. It runs in any modern browser.

## What it does

- Sample data: 32 employees, 4 pods (each with a lead), 25 brands (20 solo = 80%, 5 with 2–3 employees).
- Multi-employee brands include separate processes, a shared process (minimum 2 on Saturdays), and an employee spanning two brands.
- Per-process operating calendar: 365 days, daily except public holidays, or Sundays and public holidays off. Minimum staff and weekday overrides are configurable.
- Roster generation for any month, with weekly offs, public holidays, leaves, comp-offs and preferred off days.
- Views: Company, Pod, Brand, Process, Employee, plus a Setup tab to edit assignments and rules without touching code.
- Manual editing: click a roster cell to cycle W → WO → L → CO. Validation re-runs instantly.
- Change handling: apply a leave or comp-off after generation and see hard issues before and after, with ranked cover suggestions.

## How it works

- `seed()` creates the sample data.
- `gen()` builds each employee's calendar, then places one weekly off per Monday–Sunday week. It prefers days that keep coverage slack at or above zero, then the employee's preferred day, then spreads offs fairly across weekdays.
- `validate()` recomputes working vs required staff for every process on every day.
- Hard issues: coverage gap, missing weekly off, invalid cover. Soft issues: off day not on preference, working on a closed day.
- `sugg()` ranks cover candidates (same pod first, idle before already working).

## Assumptions

- Weeks run Monday to Sunday and need 1 weekly off (weeks of 5+ days in the month).
- An employee can cover at most one extra process per day.
- A brand's pod comes from its first assigned employee.
- Shifts are not modelled.
- Changing configuration regenerates the roster and discards manual edits.
- Data lives in memory only and resets on refresh.

## Tell us how you think

1. **Modelling.** Employees (pod, lead flag, preferred off day), brands, and processes (calendar, minimum staff, weekday overrides) are linked by an assignment table. One employee can hold many processes and one process can have many employees.
2. **Generation and checking.** The generator builds the calendar and places weekly offs by coverage slack, preference and fairness. The validator then recomputes working vs required staff for every process every day.
3. **Solo vs multi-employee brands.** No special case: a solo brand is a process with one assignee, so any off day or leave is an immediate gap, while shared processes can absorb absences when slack exists.
4. **Solo owner unavailable.** The coverage cell turns red and a hard issue names the process, date and cause. The app suggests ranked cover candidates, or says a manager decision is needed if none exist.
5. **Conflicts and insufficient staffing.** Coverage beats preferences. Conflicts are reported as hard issues or soft notes and never silently dropped. The roster shows "Not ready to publish" until hard issues reach zero.
6. **Automation vs human control.** Calendars, weekly-off placement and checks are automated. Applying covers, approving leave and manual edits stay with the manager because they involve people and trade-offs.
7. **Doubling the team.** Add a backend database, move to a constraint solver (e.g. OR-Tools CP-SAT), validate incrementally per affected day, and add skills, shifts and role-based approvals.
8. **One more week.** Persistence, manual locks that survive regeneration, weekly-off swap suggestions between co-assignees, CSV export, and a pod lead → ops manager approval flow.
