# Charlies 3D Printing

Responsive Sydney 3D-printing storefront. The static frontend is suitable for GitHub Pages. The Node API is a separate service because GitHub Pages cannot run Express or safely store Stripe secret keys.

## Publish on GitHub Pages
Open Settings → Pages. Choose Deploy from a branch, select main and /(root), then Save. Expected address: https://charliesawkins-dev.github.io/3D-Printing-Sydney/

## Enable Stripe and custom quote emails
Deploy server.js and package.json to a Node hosting service. Configure environment variables from .env.example there. Use a Stripe test secret first; never put the Stripe secret in this repository. Configure SMTP for quote delivery. Set FRONTEND_URL to the Pages URL and ALLOWED_ORIGIN to its origin. Then set API_BASE_URL in config.js to the deployed API HTTPS URL and commit the change.

Before launch, replace the example contact email with an inbox you control, confirm the starter product prices/designs, add real product photos, and define shipping, collection, refund and privacy policies. Current product illustrations are CSS artwork, not photos. Checkout is not live until Stripe and the API are configured and tested.