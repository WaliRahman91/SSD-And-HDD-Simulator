# SSD and HDD Scheduling Simulator

A web app that shows how disk scheduling algorithms order requests on hard drives and solid state drives, with animated charts.

## Algorithms
**HDD (12):** FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK, N-Step SCAN, FSCAN, EDF, FD-SCAN, Priority SCAN, Anticipatory

**SSD (4):** NOOP, MQ-Deadline, BFQ, Kyber

These are simplified versions written for learning, not copies of real operating system schedulers.

## What it shows
- HDD: the order of head movement and total seek distance
- SSD: a request timeline, waiting time and average turnaround time

## Tech stack
React and Vite (front end), Node.js and Express (back end)

## Running it
Start the back end (port 5000):

```bash
cd backend
npm install
npm start
```

In a second terminal, start the front end (the folder is named `forntend`):

```bash
cd forntend
npm install
npm run dev
```
