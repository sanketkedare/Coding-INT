# ⚡ Zero-Friction Coding Interview Boilerplates (2026 Edition)

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite)
![Tailwind](https://img.shields.io/badge/Tailwind-4-38B2AC?logo=tailwind-css)

Welcome to the ultimate repository for high-performance coding interviews. This project contains **5 distinct, professional-grade boilerplate templates** designed to eliminate setup friction and let you focus entirely on your code.

---

## 🎓 Student Success Guide: How to Ace Your Interview

Live coding interviews aren't just about the solution; they're about **clarity**, **speed**, and **professionalism**.

### 1. Preparation (Day Before)
- **Clone this repo**: Familiarize yourself with every folder.
- **Run the install**: Run `npm install` in all folders to ensure your cache is warm.
- **Practice one task**: Try implementing a simple "Todo List" in the React folder or a "Login API" in the Node folder.

### 2. During the Interview (Live)
- **Talk while you code**: Explain your thought process. "I'm using the included `fetchWrapper` to handle potential API errors."
- **Don't over-engineer**: Use the minimal tools provided. These boilerplates are lightweight for a reason.
- **Save often**: Keep your progress visible to the interviewer.

---

## 📝 Common Interview Challenges

| Project | Common Tasks Asked | included Advantage |
| :--- | :--- | :--- |
| **01-JS-Utils** | Build a Search Bar with Debounce | `debounce()` skeleton ready in `utils.js` |
| **02-UI-Proto** | Build a Responsive Card Grid | Tailwind v4 via CDN for instant styling |
| **03-React-Ent** | Fetch data and display a list | `useFetch` hook and `App.jsx` ready |
| **04-Node-API** | Create a CRUD for "Products" | MVC structure and MongoDB config ready |
| **05-Next-Ent** | Implement SSR or Server Actions | Type-safe RootLayout and Next 16 setup |

---

## 🛠 Project Suite Overview

| Folder Name | Best For |
| :--- | :--- |
| **[`01-core-javascript-utils`](./01-core-javascript-utils)** | Data Structures, Algorithms, Utility Functions |
| **[`02-modern-ui-prototyping`](./02-modern-ui-prototyping)** | Rapid UI building, CSS/HTML/JS tasks |
| **[`03-react-vite-enterprise`](./03-react-vite-enterprise)** | Modern SPA development, Hooks, State Management |
| **[`04-node-express-mongoose-api`](./04-node-express-mongoose-api)** | RESTful APIs, Backend Patterns, MVC Structure |
| **[`05-nextjs-enterprise-template`](./05-nextjs-enterprise-template)** | Full-stack apps, App Router, SSR/SSG tasks |

---

## 📂 Template Deep Dive & Explained Skeletons

### 🏗 01. `core-javascript-utils`
- **`fetchWrapper`**: Pre-fills the boilerplate for fetch calls. Interviews often ask you to handle timeouts or status codes; add them here.
- **`debounce` / `throttle`**: Essential for performance tasks (search bars, scroll events).

### 🎨 02. `modern-ui-prototyping`
- **Tailwind v4 CDN**: No build step required. Just add classes like `text-bold` or `bg-slate-900` and see the results instantly.
- **`script.js` Reference**: Already linked at the bottom of `index.html`. Perfect for raw DOM manipulation tasks (e.g., "Add a card on button click").

### ⚛️ 03. `react-vite-enterprise`
- **`src/hooks/useFetch.js`**: A standard custom hook skeleton.
  - *Interviewer Hint*: "I've abstracted the data fetching logic into a custom hook for reusability."
- **Vite 8**: Optimized HMR (Hot Module Replacement) so your changes appear instantly.

### 🍃 04. `node-express-mongoose-api`
- **MVC Pattern**: Separating logic into `routes/`, `controllers/`, and `models/` shows you understand enterprise architecture.
- **Error Handling**: The `middlewares/errorHandler.js` is already integrated. It prevents server crashes and returns clean JSON errors.

### 🚀 05. `nextjs-enterprise-template`
- **App Router Architecture**: Demonstrates knowledge of the most modern Next.js patterns.
- **Type Safety**: The `layout.tsx` is strictly typed. Interviewers value candidates who prevent "any" types in production code.
- **Server Actions Ready**: Next.js 16 is optimized for server-side logic; keep your sensitive code in `lib/` or server components.

---

## 🚀 Quick Setup Tips (For Students)

1. **The "Clean Slate" Rule**: All entry points (App.jsx, page.tsx, index.html) render a single `<h1>`. This is your starting point. No need to delete standard React logos anymore!
2. **CDN for UI**: In `02-modern-ui-prototyping`, we use the **Tailwind CSS Play CDN**. This means you can use Tailwind classes without running any build process/terminal.
3. **Environment Variables**: Always check `.env.example` (or create one) before running the Node/Next.js projects.

---

## 📜 Contribution & License
This project is open-source under the MIT License. If you found a common interview task not covered here, feel free to contribute!

---

**You've got this! Good luck with your coding round.** 🚀
