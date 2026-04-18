# Supabase Waitlist Demo

This is a minimal **Next.js** application that demonstrates how to build a waitlist using **Supabase** for authentication and data storage.

## Features

- **Server‑side authentication** with Supabase Auth Helpers.
- Simple login / sign‑up flow.
- Protected dashboard that only approved users can access.
- Example waitlist page.
- Re‑usable UI components (Navbar, AuthButton, etc.).

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repo-directory>
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or using Yarn
   # yarn install
   ```

3. **Configure environment variables**
   - Copy the example file:
     ```bash
     cp .env.example .env.local
     ```
   - Fill in the values from your Supabase project's API settings (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, etc.).

4. **Run the development server**
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:3000`.

5. **Deploy**
   The app can be deployed to Vercel or any platform that supports Next.js. Ensure the environment variables are set in the deployment environment.

## Project Structure

- `app/` – Next.js app router pages.
- `components/` – Re‑usable React components.
- `utils/supabase/` – Supabase client helpers for server and client side.
- `public/` – Static assets (e.g., images).

## License

MIT © Tinloof
