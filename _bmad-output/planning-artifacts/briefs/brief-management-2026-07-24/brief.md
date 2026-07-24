---
title: "Product Brief: Employee Management System"
status: draft
created: 2026-07-24
updated: 2026-07-24
---

# Product Brief: Employee Management System

## Executive Summary

The Employee Management System (EMS) is a full-stack **learning project** `[ASSUMPTION]` built to practice a modern web development workflow using **React** (frontend), **FastAPI** (backend/API), and **PostgreSQL** (database). It models a realistic internal HR tool — employee records, departments, roles, and day-to-day HR operations like leave requests — for a small-to-medium organization.

The goal is hands-on experience with the stack (REST API design, relational data modeling, auth, CRUD-heavy UI patterns), using a domain realistic enough to force genuine design decisions but familiar enough that the "what" doesn't get in the way of the "how."

## The Problem

Small organizations without a dedicated HRIS (Human Resources Information System) often track employee data in spreadsheets or scattered documents `[ASSUMPTION]`. This makes it hard to answer simple questions ("who reports to whom," "who's on leave this week," "what's this employee's role and start date") and creates a risk of stale or duplicated data.

## The Solution

A web application where:
- HR admins/managers can create, view, update, and deactivate employee records.
- Employees belong to departments and have a reporting manager (self-referencing org structure).
- Role-based access control distinguishes at least Admin, Manager, and Employee views `[ASSUMPTION]`.
- Employees can view/update their own profile and submit requests (e.g., leave) `[ASSUMPTION]`; managers can approve/reject.
- A React SPA consumes a FastAPI REST API, with PostgreSQL as the system of record.

## Who This Serves

- **HR Admin** — full access; manages employee lifecycle (onboarding, transfers, offboarding), departments, and roles.
- **Manager** — views/manages their direct reports; approves leave/requests for their team.
- **Employee** — views and edits their own profile, submits requests, sees limited org info (e.g., their team, the directory).

(`[ASSUMPTION]` — exact role set and permissions to be firmed up during requirements/PRD.)

## Scope

**In (v1):**
- Employee CRUD (profile, department, job title, manager, start date, status)
- Department/org structure management
- Authentication and role-based authorization (Admin / Manager / Employee)
- Leave request submission and manager approval workflow `[ASSUMPTION]`
- Employee directory / search
- React frontend, FastAPI backend, PostgreSQL database, with a documented REST API

**Out (v1):**
- Payroll, benefits administration, or any compliance-sensitive HR functionality
- Integrations with third-party HRIS/identity providers
- Multi-tenant / multi-company support
- Mobile app (web-responsive only)

## Success Criteria

- **Learning objectives met:** working knowledge of building/consuming a FastAPI REST API from React, modeling relational data in PostgreSQL (including self-referencing relationships and RBAC), and implementing auth end-to-end.
- **Functional completeness:** the in-scope CRUD and workflow features work correctly and are covered by basic tests.
- **Code quality:** clear separation of concerns (API layer, data layer, UI components), reasonably documented, deployable/runnable locally without friction.

## Vision

If extended beyond a learning exercise, this could grow into a lightweight, self-hostable HRIS alternative for very small teams that don't need (or want to pay for) enterprise HR software — adding features like leave calendars, org charts, and basic reporting. That's a stretch goal, not a commitment for v1.

---

**Note:** This brief was drafted fast-path with `[ASSUMPTION]` tags in place of a full discovery conversation, per explicit request (sample/learning project, low stakes). Review the tagged assumptions and flag anything that should change before this feeds into a PRD.
