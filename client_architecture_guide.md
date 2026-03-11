# Client Source Code Guide (`client/src`)

This guide provides a brief overview of the directory structure and the specific roles of each file within the frontend application.

---

## 📂 Root Files
*   **`main.tsx`**: The main entry point. It initializes React and provides the global `QueryClient` (for data fetching) and `Toaster` (for notifications) to the entire app.
*   **`App.tsx`**: The top-level component that defines the overall page layout and handles client-side routing.
*   **`index.css`**: Contains global styles, including Tailwind CSS directives and custom font imports.

---

## 📂 `pages/` (The Views)
*   **`Dashboard.tsx`**: The heart of the website. It fetches "Health" and "Discrepancy" data from the backend and coordinates the display of all sub-components.
*   **`not-found.tsx`**: A fallback page shown if a user navigates to a non-existent URL.

---

## 📂 `components/` (Interface Elements)
*   **`RpcTester.tsx`**: The interactive testing suite. Contains the logic for triggering different Ethereum RPC methods and displaying the returned values.
*   **`ProviderCard.tsx`**: A reusable UI card that displays the real-time status, latency, and reliability of a specific RPC provider (e.g., Alchemy).
*   **`DiscrepancyList.tsx`**: A specialized table that renders a history of occurrences where RPC providers disagreed on blockchain data.
*   **`ui/` (Folder)**: A library of low-level generic components (Buttons, Cards, Inputs, Toasts) built using the Radix UI primitives and Tailwind styling.

---

## 📂 `hooks/` (Logic Layer)
*   **`use-proxy.ts`**: Contains "Custom Hooks" (`useHealth`, `useRpcTest`). This is where the React components "talk" to the backend API. It includes automated polling logic to keep the dashboard numbers updated every 2 seconds.

---

## 📂 `shared/` (The Contract)
*Note: This folder contains logic shared between the frontend and the backend to ensure they speak the same language.*

*   **`routes.ts`**: Defines the API endpoints (URLs) for the RPC and Health checks so the frontend always knows exactly where to send requests.
*   **`schema.ts`**: Defines the "Structure" of the data using Zod. If the backend sends back data that doesn't follow these exact rules, the frontend will identify it as invalid.

---

## 📂 `lib/` (Utilities)
*   **`utils.ts`**: Contains small helper functions (like `cn` for concatenating Tailwind classes) that are used across multiple files to keep the code clean.
