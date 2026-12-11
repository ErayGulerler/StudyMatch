# Introduction

## Purpose

Students often want to study with someone, but finding a partner who takes the same subject, studies the same way and is free at the same time is mostly luck. Course group chats and notice boards show who exists, not who fits. StudyMatch solves this by matching students on data they enter once: university, subjects, study level, preferred study style and a weekly availability schedule. A student can then contact the suggested partners through study groups and plan sessions with them.

The goal of the system is that a student can go from "I need someone to study Mathematics with" to a scheduled study session without leaving the application.

## Scope

The first version covers four areas:

- **Identity & Account** – registration, login, logout and the account status managed by administrators.
- **Profile & Matching** – the study profile, the weekly availability and the partner search with a simple, explainable score.
- **Groups & Sessions** – study groups with one organiser, joining and leaving, ownership transfer, and scheduling study sessions.
- **Moderation** – reporting a student, reviewing reports and suspending or reactivating accounts.

Messaging, video calls, file sharing, email verification and automatic reminders are **outside** this version. Groups therefore show a location or a meeting link, but communication itself happens outside StudyMatch.

## Users

- **Visitor** – a person without an account who can register.
- **Student** – the main user. Manages a profile, searches for partners, joins or organises groups and sessions, and can report other students.
- **Group organiser** – a student in a particular group who manages its sessions. It is a role inside a group, not a separate account type.
- **Administrator** – reviews reports and suspends or reactivates student accounts. Administrator accounts are created outside the application.

## System overview

StudyMatch consists of three applications:

- the **Student Application** used by students,
- the **Admin Panel** used by administrators,
- the **Backend Server**, which both clients call through a REST API over HTTPS.

The backend is one deployable server divided into four logical modules matching the areas above. Each module has its own service (IdentityService, ProfileService and MatchingService, GroupSessionService, ModerationService) and its own part of the API. Modules do not read each other's tables. They communicate through services; the most important one is session validation, provided by Identity & Access and used by every protected endpoint.

![System services and clients](../class-diagrams/diagrams/00_system_services.png)

## Shared conventions

These rules apply to every module and every endpoint in this document:

- Base path `/api/v1`, JSON bodies, unknown request fields are rejected.
- Every protected request carries `Authorization: Bearer <access_token>`. The acting user and role are always taken from the validated token, never from the request body.
- IDs are UUIDs, timestamps are ISO 8601 in UTC, and the clients display times in Europe/Warsaw.
- Every error has the same shape: `{ "error": { "code", "message", "timestamp" } }`.
- A rejected request leaves all stored data unchanged.

## How to read this document

The following chapters describe one module each. Every chapter follows the same order: what the module is responsible for, its business objects and their states, the main scenarios with their sequence diagrams and endpoints, and the acceptance criteria for the related user stories. The full OpenAPI contracts are in `docs/api/`.
