Here is the complete `README.md` in a single markdown code block:

```markdown
# FASNet V2 - Frontend Client

Welcome to the official web client for **FASNet V2**, the enterprise-grade student ecosystem built for the Faculty of Applied Sciences at Wayamba University of Sri Lanka.

This repository houses the modern user interface, transitioning from our original React SPA to a robust Server-Side Rendered application. It handles everything from the Academic Workspace (GPA tracking, module resources) to the Society Workspace (event RSVPs, club directories).

## 🚀 Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) (App Router) for server-side rendering and optimized performance.
- **Language:** TypeScript for strict type safety and smoother team collaboration.
- **Styling:** Tailwind CSS with a customized, mobile-first glassmorphism theme.
- **Data Fetching:** TanStack Query (React Query) for aggressive caching and seamless context switching.
- **State Management:** Zustand (for lightweight global state).

## 🛠️ Local Development Setup

**1. Clone the repository:**
```bash
git clone https://github.com/your-org/fasnet-v2-frontend.git
cd fasnet-v2-frontend
```

**2. Install dependencies:**
```bash
npm install
```

**3. Configure Environment Variables:**
Copy the template environment file and update the variables to point to your local development backend API.
```bash
cp .env.example .env.local
```

**4. Run the development server:**
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the application running.

## 📁 Key Directory Structure

- `/app`: Core Next.js routing, page layouts, and the dynamic Workspace Switcher.
- `/components`: Reusable UI elements (stat cards, navigation, unified loaders).
- `/lib`: Utility functions, API client configurations, and TypeScript interfaces.
- `/hooks`: Custom React hooks handling business logic and TanStack Query calls.
- `/store`: Zustand global state slices for lightweight client state management.

## 🤝 Contributing

We are building this to enterprise standards. Please read our Contribution Guidelines in the `fasnet-docs` repository before submitting a Pull Request.

- All feature branches must be created from `main`.
- Ensure your code passes TypeScript compilation and linting before pushing.
- Pull Requests require review from a core team member before merging.

---

*Initiated by the 23/24 Batch | Lead Maintainer: [@KasunHerath-dev](https://github.com/KasunHerath-dev) (Kasun Herath)*
```
