# Blood Collection Routing: MILP Model

A mixed-integer linear program that decides which blood donation requests a
centre accepts, in which time slot, and how a single vehicle collects them.

## Problem

A blood transfusion centre (node 0) collects blood from three donation sites
using one vehicle. There are 10 donation requests, each with a site, a number
of units (1 or 2) and up to three acceptable time slots in priority order
(slots 9 to 12). The vehicle makes at most 3 tours between 7:00 and 16:00.

Rules modelled:

1. Each request is rejected or accepted in exactly one acceptable slot. The 2nd and 3rd priority slots cost 1 and 2 penalty points.
2. Each site has a limited number of beds per slot.
3. Tours are numbered in time order, start and end at the centre, and visit each site at most once.
4. The first tour leaves at 7 or later, each tour leaves after the previous one returns, and every tour is back by 16.
5. Each accepted request is collected in exactly one tour that visits its site after the donation ends. A tour carries at most 5 units.
6. Collected blood must reach the centre within 3 hours of the end of the donation.

Objective: maximise `8 * units collected - travel time - penalties`.

## Model

Binary variables for slot acceptance, request-to-tour assignment, arcs and
tour usage; continuous variables for departure and return times. Time
consistency is enforced with big-M constraints, which also rule out subtours.

## Files

- `model.ipynb`: the formulation and the `solve_model(data, ...)` function
- `data`: instance (sites, beds, travel times, requests)

## Usage

    pip install "pulp<3" highspy

`solve_model(DATA)` returns the optimal objective and the plan. Two flags
switch off rule 6 or the vehicle capacity, to see their effect.

## Result on the given instance

| Model | Objective |
|---|---|
| Full model | 70 |
| Without rule 6 | 73 |
| Without vehicle capacity | 72 |

Optimal plan (objective 70): tour 1 follows 0 -> 3 -> 2 -> 1 -> 0 and collects
requests 1, 6, 7, 8 (back at 12). Tour 2 follows 0 -> 1 -> 0 and collects
requests 2, 3, 4 (back at 14). Requests 5, 9, 10 are rejected.

## Tools

Python, PuLP, HiGHS.
