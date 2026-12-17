# Lasbit

Automated Ghana data and airtime subscription web app powered by Hubtel.

## Overview

Lasbit is a mobile-first web application designed to handle data and airtime top-up requests in Ghana. It splits the frontend interface from backend checkout and payment processing so sensitive keys, payment verification, and fulfillment logic stay secure on the server.

## How It Works

1. **User Selection & Checkout Request:** The user browses available data or airtime plans in the frontend interface (`index.html` and `style.css`), enters their details, and submits a checkout request handled by `script.js`.
2. **Backend Checkout Initialization:** The frontend sends a `POST` request to `/api/checkout/initiate` on the backend server rather than exposing secret keys or charging directly from the browser.
3. **Payment & Fulfillment:** The backend verifies payment (such as via payment gateway / Hubtel integration), manages webhooks and idempotency, and triggers data/airtime delivery through Hubtel.
4. **Status Feedback:** The frontend displays clear status updates to the user while keeping payment verification, webhooks, credentials, and admin/top-up controls server-side.

## Project Structure

- `index.html` — Page layout, plan options, and checkout form structure.
- `style.css` — Mobile-first styling and visual layout.
- `script.js` — Client-side interaction, checkout validation/submission (`POST /api/checkout/initiate`), and status messages.

## Backend & Environment Notes

Before going live, implement the server-side endpoints (such as `/api/checkout/initiate` and webhook handlers) and store all API keys, payment gateway credentials, and secrets in environment variables (`.env`)—never inside frontend code or version control.
