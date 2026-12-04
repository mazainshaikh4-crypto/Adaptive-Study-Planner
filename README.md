# Adaptive Study Planner

A web application that helps college students identify weak topics, track learning progress, and generate personalized weekly study schedules using Bayesian Knowledge Tracing (BKT) and adaptive learning techniques.

## Features

- **Weak Topic Identification:** Uses Bayesian Knowledge Tracing (BKT) to estimate mastery levels and pinpoint concepts that need extra review.
- **Progress Tracking:** Monitors student performance and topic mastery over time.
- **Personalized Weekly Schedules:** Automatically generates tailored study plans based on current knowledge states and learning priorities.

## Tech Stack

- **Language:** TypeScript (99.2%)
- **Build Tool:** Vite (`vite.config.ts`)
- **Template:** Built from the Google AI Studio repository template

## Project Structure

```text
Adaptive-Study-Planner/
├── src/               # Application source code
├── .env.example       # Environment variable template
├── index.html         # HTML entry point
├── metadata.json      # Application metadata
├── package.json       # Project dependencies and scripts
├── tsconfig.json      # TypeScript configuration
└── vite.config.ts     # Vite bundler configuration
