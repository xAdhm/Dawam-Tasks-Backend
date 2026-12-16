# Dawam (backend: Dawam-Tasks-Backend)

Dawam (دوام, "continuity") is Adham's personal task and habit tracker. It's his flagship portfolio project and it's live.

- Live app: https://dawam-tasks.vercel.app
- This repo: xAdhm/Dawam-Tasks-Backend (Spring Boot REST API, Docker on Render, https://dawam-api.onrender.com)
- Frontend repo: xAdhm/Dawam-Tasks-Web (Next.js on Vercel)
- Auth + Postgres: Supabase (same project for frontend and backend)

This file was written from the chat where all of the current code was built. If something here doesn't match the code, trust the code and tell Adham what was different.

## Working with Adham

- Keep responses short and direct. No em dashes.
- One step at a time. Give one step, then wait for him to report back.
- Do only what he asks. If something else seems needed, ask first.
- Read the relevant files before proposing a fix. Never guess at a cause. If a fix is a guess, say so plainly.
- When there are real options, lay them out and let him choose. Don't pick for him.
- Edit files directly. After a change, say which files changed and what to test.
- Backend changes must compile before you say they're done. He gets frustrated by code that shows errors.
- He runs and tests the app himself. Don't start the server or run long chains of terminal commands unless he asks.
- Commit or push only when he asks. Before any push, run `git status` and make sure no secrets (passwords, keys, `.env` files) are staged.
- Backend is his main focus (Java, Spring Boot). He develops on macOS (moved from a Windows PC in Dec 2026).

## Stack

- Java 17, Spring Boot 4.1 (Web MVC, Data JPA, Validation), Lombok, Maven wrapper
- Spring Security as an OAuth2 resource server: validates Supabase ES256 JWTs against Supabase's JWKS. The user ID is the JWT `sub` claim. There's no login or signup endpoint here; Supabase handles that.
- PostgreSQL on Supabase through the connection pooler host (Render can't reach the direct host, which is IPv6 only)
- Hibernate `ddl-auto=update` (no Flyway or Liquibase)
- Dockerfile with an `eclipse-temurin:17-jre` runtime, deployed on Render

Run locally: set `DB_PASSWORD`, then `./mvnw spring-boot:run` (port 8080, or `$PORT` if set). Only the DB password is an env var; the host, DB user and JWKS URL are in `application.properties`. The local DB is the live Supabase database, so local testing changes real data.

Build with JDK 17. Lombok fails on newer JDKs (JDK 27 gave `ExceptionInInitializerError: com.sun.tools.javac.tree.EndPosTable`). If `java -version` isn't 17, point `JAVA_HOME` at a 17 JDK before running `./mvnw`.

## Time rules (important)

The model: the user picks a time in their local timezone, the frontend converts it to UTC, the backend stores UTC, and the frontend shows it back in local time.

- The whole app runs in UTC. The Dockerfile entrypoint is `java -Duser.timezone=UTC -jar app.jar`, and `application.properties` has `spring.jpa.properties.hibernate.jdbc.time_zone=UTC` and `server.port=${PORT:8080}`.
- `Task.dueDate` is a `LocalDateTime` holding UTC. The frontend sends it as `YYYY-MM-DDTHH:mm:ss` with no `Z`.
- `GET /calendar` takes a `timezone` param (default `"UTC"`, falls back to UTC if invalid). For one-time tasks it converts the due date from UTC into the user's zone before comparing days:

```java
LocalDate taskLocalDate = task.getDueDate()
        .atZone(ZoneId.of("UTC"))
        .withZoneSameInstant(userZone)
        .toLocalDate();
```

  Recurring tasks use `recurrenceRule.isDueOn(day)`. `doneToday` is computed per day from `TaskCompletion` (`findByTaskIdAndCompletedDate`).

- Every task endpoint (list, create, update, toggle, reorder, move) also takes `@RequestParam(defaultValue = "UTC") String timezone`. `TaskController.todayIn(timezone)` gives the user's "today" for the recurring toggle, `doneToday` and `dueTodayFlag`. Never use `LocalDate.now()` without a zone: the JVM is UTC, so late evening in New York would count as the next day.

## Calendar time bug (fixed Nov 2026)

Fixed and verified on production: "today" now comes from the `timezone` param, and the frontend parses `dueDate` as UTC. A Supabase query found no backfilled `T00:00:00` one-time tasks, so no old data needed fixing.

## Endpoints

Everything needs `Authorization: Bearer <supabase jwt>` except `/health`.

- `GET /health` : public, returns `"ok"` (UptimeRobot pings it every 5 minutes to stop Render cold starts)
- `GET /me` : debug, returns plain text
- `GET /sections`, `POST /sections`, `PUT /sections/{id}`, `DELETE /sections/{id}`
- `PUT /sections/reorder` : body is an array of section IDs in order
- `GET /sections/{sectionId}/tasks`, `POST /sections/{sectionId}/tasks`
- `PUT /sections/{sectionId}/tasks/{taskId}`, `DELETE /sections/{sectionId}/tasks/{taskId}`
- `PUT /sections/{sectionId}/tasks/{taskId}/toggle` : one-time tasks flip `completed`; recurring tasks add or remove a `TaskCompletion` row for today
- `PUT /sections/{sectionId}/tasks/reorder` : body is an array of task IDs in order
- `PUT /sections/{sectionId}/tasks/{taskId}/move` : body `{ "targetSectionId": "..." }`, checks ownership of both sections, appends to the end of the target
- `GET /calendar?start=YYYY-MM-DD&end=YYYY-MM-DD&timezone=<IANA zone>` : map of every date in range to its tasks

Conventions:
- Not found and not owned both return 404 (never 403), so IDs don't leak.
- New sections and tasks get `position = current count` (added at the end).
- Reorder endpoints silently skip unknown or foreign IDs.
- No `@ControllerAdvice`; errors use Spring's default JSON with messages and binding errors included.
- The database has no `ON DELETE CASCADE`. `deleteSection` removes the section's task completions, then its tasks, then the section. `deleteTask` removes the task's completions first. Keep that order for any new delete.

`SecurityConfig`: `.requestMatchers("/health").permitAll()` comes before `.anyRequest().authenticated()`. CORS allows only `http://localhost:3000` and `https://dawam-tasks.vercel.app`. Vercel preview URLs are blocked on purpose.

## Data model

Tables: `sections`, `tasks`, `recurrence_rules`, `recurrence_rule_days`, `task_completions` (plural names, so SQL uses `tasks`, not `task`).

- `Section`: `id`, `userId` (from JWT `sub`, no FK; Supabase owns users), `name`, `position`
- `Task`: `id`, `section`, `title`, `type` (`ONE_TIME` | `RECURRING`), `dueDate` (`LocalDateTime`, UTC, one-time only), `recurrenceRule` (one-to-one, cascade all, orphan removal), `completed` (one-time only), `position` (default 0)
- `RecurrenceRule`: `frequency` (`DAILY` | `SPECIFIC_DAYS`), `daysOfWeek` (`MON`..`SUN`), `isDueOn(LocalDate)`
- `TaskCompletion`: `task`, `completedDate` (`LocalDate`), unique on `(task_id, completed_date)`
- `TaskResponse` includes `doneToday`, `dueTodayFlag` and `position`. For recurring tasks, `doneToday` is the real "done" state, not `completed`.

The `feedback` table is written straight from the frontend through Supabase (RLS plus grants). This API doesn't touch it.

## Database changes

`ddl-auto=update` can't add a NOT NULL column to a table that already has rows, so some changes were run by hand in the Supabase SQL editor:
- `due_date` changed from DATE to TIMESTAMP (existing values got `T00:00:00`)
- `position` on tasks: added as nullable with default 0, backfilled, then set NOT NULL

For a new column on a populated table, give Adham the SQL to run in Supabase first, then change the entity.

## Gotchas

- IntelliJ sometimes shows stale red "cannot resolve" errors that go away after reindexing. Check whether it actually compiles before changing code to fix them.
- Supabase's built-in email is capped at about 2 emails per hour. Fine for now.
- The Supabase MCP connector on Adham's account only lists the `ihya-sunnah` project, not Dawam's (`zvyppomoeyvpivalewwa`). For Dawam SQL, give him the query to run in the Supabase SQL editor.

## Open to-dos (found in a Nov 2026 scan, not started)

- N+1 queries: per task, the recurrence rule, its days and the completion check are separate queries, so `/tasks` takes 180 to 390ms per section. `/calendar` checks completion per day per task (about 380 queries for a month with 9 tasks). Batch-load completions for the date range and fetch rules with a join.
- `TaskRequest` doesn't validate recurring input: `RECURRING` with `frequency: null` (or `SPECIFIC_DAYS` with no days) hits a DB constraint and returns 500, not 400.
- `spring.jpa.show-sql=true` logs every query in production.
- Cleanup: the `/me` debug endpoint, unused `RecurrenceRuleRepository`, and CORS `allowCredentials(true)` (not needed with bearer tokens).

## Backlog (not started, only when Adham asks)

- Email reminders (needs an owned domain and SMTP like Brevo)
- Deadline and calendar notifications
- Alarms (needs a mobile app)
- React Native / Expo mobile app (this API stays the same)
