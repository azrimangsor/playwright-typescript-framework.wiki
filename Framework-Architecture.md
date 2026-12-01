# Design Philosophy

The framework follows several engineering principles:

Separation of Concerns

Keep test logic separate from page interactions.

Tests
 │
 ▼
Page Objects
 │
 ▼
Utilities / Services
 │
 ▼
Playwright Core

Reusability
Maintainability

Folder Structure

project-root
│
├── tests
├── pages
├── fixtures
├── data
├── utils
├── config
├── reports
├── test-results
├── playwright.config.ts
└── package.json