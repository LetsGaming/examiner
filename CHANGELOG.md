# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-04

First tagged version. AP2 Trainer prepares for the IHK AP2 exam (FIAE and
FISI). It has a Node.js, Express, TypeScript and SQLite backend and an Ionic and
Vue frontend.

### Added

- Registration, login and account management.
- Exam generation with an AI provider (OpenAI, Anthropic, Google or Mistral),
  with a server key or a key that each user stores encrypted.
- Task pools, exam sessions, AI evaluation of answers and a second opinion.
- Answer editors for multiple choice, tables, SQL, PlantUML and file uploads.
- Practice mode, review of due tasks, history, statistics and data export.
- Task reports and an admin view for tasks, users, pools and database backups.
- Docker images for backend and frontend, built by `docker-compose.yml`.

### Changed

- Node.js 22.18 or newer is required. CI and the Docker images use Node.js 22.

### Security

- Updated dependencies. `npm audit` reports no known vulnerabilities for backend
  and frontend.
