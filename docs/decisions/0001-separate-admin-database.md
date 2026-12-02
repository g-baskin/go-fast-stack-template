# ADR-0001: Keep admin identities in a separate database

Status: Accepted (records the existing design).

## Context

An admin signs in to the dashboard to manage app users. Signing in to the app must not, by itself, establish an admin session.

## Decision

Keep admin identities, admin sessions and the admin audit log in the admin database (`ADMIN_DATABASE_URL`). Keep app users and their sessions in the app database (`DATABASE_URL`). The dashboard uses its own auth instance for sign-in and a separate connection to manage app users through `auth.UserAdmin`.

## Consequences

The web app does not need the admin database to authenticate a user. The dashboard, however, needs both databases. Operators must migrate and back up both. A change to an app user and its admin audit entry cannot share one database transaction, so the dashboard records the intent before the change and the outcome afterwards.

A single shared user table with an admin role would simplify migrations and backups, but admin sign-in would then depend on the app identity store.

[Admin database wiring](../../apps/admin/cmd/admin/main.go)
