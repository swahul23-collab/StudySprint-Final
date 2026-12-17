# StudySprint — Smart Study Planner

StudySprint is a web-based study planner that helps students record study sessions, review their study habits, identify subjects that need more attention, and track progress toward a weekly study-hours goal.

- **Live application:** https://study-goal-spark.lovable.app/
- **Built with:** Lovable, React, TypeScript, TanStack Start, and Vite
- **Project status:** Deployed

## Features

### Dashboard
- View study activity for a rolling seven-day period.
- Track completed hours against a configurable weekly goal.
- Review daily activity and subject distribution charts.
- See study-session totals, average confidence, and subjects that may need more attention.
- Receive study alerts based on recorded activity and goal progress.

### Study sessions
- Add a session with its date, subject, duration, and confidence rating.
- Use built-in subjects or add custom subjects.
- Validate session details, including duration, date, and confidence rating.
- Edit or delete previously recorded sessions.

### Study history
- Browse saved sessions, with the newest entries first.
- Filter records by subject and date range, and search the history.

### Goals and settings
- Set a weekly study-hours target.
- Configure study-related alert settings.
- Manage custom subjects.
- Clear saved study data with confirmation.

## Screenshots

### Dashboard (desktop)
![StudySprint dashboard](screenshots/dashboard.png)

### Add a study session
![Add a study session](screenshots/add-session.png)

### Study history
![Study history](screenshots/history.png)

### Goals and settings
![Goals and settings](screenshots/goals-settings.png)

### Dashboard (mobile)
![StudySprint mobile dashboard](screenshots/mobile-dashboard.png)

## How the weekly calculation works

StudySprint uses a **rolling seven-day window**: today and the six calendar days immediately before today. It is not a fixed Monday-to-Sunday week. The same date window is used for weekly totals and related progress calculations.

## Data storage and privacy

Study sessions and settings are stored in the browser's **LocalStorage** on the device and browser where the application is used. Data remains available after a page refresh in that browser, but it is not automatically synchronized across different browsers or devices. Clearing browser site data may remove locally stored records.

The current project does not require a paid AI API for its study-planning features.

## Technology stack

- React 19 and TypeScript
- TanStack Start, TanStack Router, and TanStack Query
- Vite
- Tailwind CSS v4
- shadcn/ui, Radix UI, and Lucide icons
- Recharts
- Vitest and Testing Library
- Bun for package management and scripts
- Lovable for AI-assisted development and hosting

## Run locally

### Requirements

- [Bun](https://bun.sh/) installed
- Git (if cloning the repository)

### Setup

```bash
git clone <your-repository-url>
cd <repository-folder>
bun install
bun dev
```

Open the local URL printed in the terminal by Vite.

## Available scripts

| Command | Description |
|---|---|
| `bun dev` | Start the local development server |
| `bun run build` | Create a production build |
| `bun run build:dev` | Create a development-mode build |
| `bun run preview` | Preview the built application |
| `bun run test` | Run the test suite once |
| `bun run test:watch` | Run tests in watch mode |
| `bun run lint` | Run ESLint |
| `bun run format` | Format the project with Prettier |

## Project structure

```text
StudySprint/
├── public/                 # Static public assets
├── src/
│   ├── components/         # Shared application and UI components
│   ├── hooks/              # Reusable React hooks
│   ├── lib/                # Study logic, storage, and tests
│   ├── routes/             # Dashboard, session, history, and settings pages
│   ├── routeTree.gen.ts    # Generated TanStack route tree
│   ├── router.tsx          # Router configuration
│   └── styles.css          # Global styles
├── package.json            # Dependencies and scripts
├── bun.lock                # Bun lockfile
├── vite.config.ts          # Vite configuration
├── vitest.config.ts        # Vitest configuration
└── README.md
```

## Deployment

The production application is hosted through **Lovable**:

https://study-goal-spark.lovable.app/

For future updates, use the connected Lovable project and its GitHub integration/sync workflow if enabled. The repository is the source-code record; Lovable remains the deployment platform for the live site.

## Contributing

1. Create a branch for your change.
2. Install dependencies with `bun install`.
3. Make and test your changes.
4. Run `bun run test`, `bun run lint`, and `bun run build` before submitting a pull request.

## License

No license has been specified yet. Unless a license is added to this repository, the project should be treated as having all rights reserved by its owner.
