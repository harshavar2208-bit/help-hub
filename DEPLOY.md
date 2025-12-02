# How to Deploy HelpHub

To make your application accessible to other people (customers and workers) on the internet, you need to **deploy** it.

Since this is a static React application (Frontend only), the easiest way to deploy it for free is using **Netlify** or **Vercel**.

## Option 1: Drag & Drop to Netlify (Easiest)

1.  **Locate the Build Folder**:
    *   Go to your project folder: `C:\Users\harsh\.gemini\antigravity\scratch\community-help-hub`
    *   Find the folder named `dist`. This folder contains your "production ready" website.

2.  **Deploy**:
    *   Open your web browser and go to [https://app.netlify.com/drop](https://app.netlify.com/drop).
    *   Drag and drop the `dist` folder onto the page.
    *   Netlify will upload your site and give you a public URL (e.g., `https://random-name.netlify.app`).

3.  **Share**:
    *   Send this URL to anyone! They can open it on their phone or computer.

## Option 2: Vercel (Recommended for updates)

1.  Install Vercel CLI: `npm install -g vercel`
2.  Run `vercel` in your terminal.
3.  Follow the prompts to deploy.

## Important Note
This application currently uses **Mock Data** (fake data stored in the browser).
*   **Data Persistence**: Changes (like new requests or chats) are saved in the browser's memory. If you refresh or open it on a different device, the data will reset or be different.
*   **Real Backend**: To have a shared database where all users see the same live data, you would need to build a Backend API (Node.js, Python, etc.) and a Database (PostgreSQL, MongoDB).
