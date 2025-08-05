
### 🍕 **Pizza Order Web App – Full Stack MERN-Style Project**

This is a **full-featured pizza ordering web application**, designed and built using modern web technologies with a clear focus on **user experience**, **performance**, and **modular design**. The project demonstrates a complete workflow from frontend to backend with styling and database integration.

---

### 🔧 **Tech Stack Used**

* **Frontend**: React + TypeScript (using Vite for fast development)
* **Styling**: Tailwind CSS and ShadCN UI components
* **Backend**: Node.js with Express (custom server and route handling)
* **Database/ORM**: Drizzle ORM for type-safe database queries
* **Build Tools**: Vite, PostCSS, tsconfig
* **Deployment Ready**: Supports modular routing, dynamic imports, and scalability

---

### 🧩 **Project Structure**

* **`client/`** – Frontend React app with:

  * `App.tsx`, `main.tsx` as entry points
  * `components/` – Reusable UI elements (like `menu-section`, `checkout-modal`, `hero-section`)
  * `pages/` – Page-based routing (like `home`, `not-found`)
  * `hooks/` – Custom React hooks (e.g., `use-cart`, `use-toast`)
  * `lib/` – Utility files and data (e.g., menu items, query client)

* **`server/`** – Express server with:

  * `db.ts` – Handles database configuration
  * `routes.ts` – API route handlers
  * `storage.ts` – Likely handles file or order storage logic
  * `vite.ts` – Custom Vite server config (e.g., for SSR or middleware)

* **`shared/`** – Shared schema and type definitions across client/server

---

### ✨ **Key Features**

* 🔥 Fast-loading React frontend using Vite
* 🎨 Beautiful, reusable UI with Tailwind CSS & component libraries
* 🛒 Interactive menu and shopping cart experience
* ✅ Checkout modal with user confirmation
* 📱 Responsive layout for mobile and desktop
* 🔄 Reusable UI elements: buttons, modals, sliders, cards, etc.
* 🧠 Smart component-based architecture (clean separation of concerns)
* 💾 Drizzle ORM integration for robust backend data handling

