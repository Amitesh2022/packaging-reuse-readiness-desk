# Packaging Reuse Readiness Desk

## One-sentence benefit

Helps brands and retailers prepare packaging for reuse, refill, recycling, and clearer customer information.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Packaging Reuse Readiness Desk](docs/screenshot.png)

## Main features

- See packaging programmes in one shared view.
- Search by programme, owner, or status.
- Add a reuse or refill programme.
- Set ownership and priority.
- Move work through review and approval.
- See progress and urgent blockers.

## Technology used

- Vue and TypeScript for the browser application.
- Spring Boot and Java for the service.
- Automated store and Java tests.

## Installation instructions

Install the browser application:

```bash
npm ci
npm run dev
```

Run the Java service in another terminal:

```bash
cd backend
mvn spring-boot:run
```

## Commercial licensing/contact

For commercial use, partnership, or a tailored version, contact [Amitesh2022](https://github.com/Amitesh2022).

## Business problem and users

New EU packaging rules require less waste, more recycling, and stronger reuse systems. Brands, shops, hospitality teams, packaging suppliers, reuse operators, and public authorities use this product to coordinate change.

## Key workflows

Review packaging programmes, search for blockers, add a programme, choose priority, assign an owner, and move it forward when evidence is ready.

## Vue highlights

Vue provides separate views, shared information, smooth updates, reusable sections, and clear search and action behaviour. Automated checks cover shared state and important actions.

## Java backend highlights

The Java service lists, searches, creates, and updates real packaging programmes. It checks requests, returns clear errors, provides a health check, and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks and stores each programme, then returns the saved result so the screen updates.

## Accessibility and responsive behaviour

Controls have clear labels, visible focus, readable status words, keyboard support, and layouts that adapt to phones, tablets, and desktops.

## Verification commands

```bash
npm test -- --run
npm run build
cd backend && mvn test package
```

## Structure

- `src` contains the Vue application and tests.
- `backend` contains the Java service and tests.
- `docs` contains the screenshot and demo.

## Tradeoffs

Information is stored in memory for easy setup. A production service would add secure access, a database, packaging evidence, supplier links, and audit history.

## Roadmap

Add packaging composition records, reuse targets, deposit-return tracking, supplier evidence, consumer labels, and country-specific requirements.
