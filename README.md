# CloFit

CloFit uses React and Vite for the frontend, Java 21 and Spring Boot for the API, and MySQL for data storage. The Java API uses the models and factories in `Website/src/main/java/com/clofit/backend`. The `Website/server` directory keeps the old Express backend for reference.

## Run locally

1. Install Java 21, Maven and Node.js 22.12 or later, and start MySQL or MariaDB. Run all commands from the `Website` directory.
2. In PowerShell, set the required environment variables before starting the backend. By default, Java uses `127.0.0.1:3306`, database `clofit`, user `root` and an empty password. The full list of variables is in `.env.example`. Spring Boot reads variables from the process environment.
3. Run `mvn package`, then `java -jar target/clofit-api-1.0.0.jar`. Open `http://localhost:4000/health` to check the API.
4. In another terminal, run `npm ci` and `npm run dev`. Open `http://localhost:8080`.

Use `ADMIN_EMAIL` and `ADMIN_PASSWORD` to create the admin account on first startup. Register customer accounts at `/signup`. The first run can load a sample catalog. Set `SEED_CATALOG=false` if you want to enter your store's products from the admin page.

You can also run `docker compose up --build` to start MySQL, the Java API and the frontend locally. Compose exposes the MySQL port locally at `3307`.

## Deploy the frontend to Vercel

1. Deploy the Dockerfile in `Website` to a service that runs Java containers. Configure MySQL on that service with `JDBC_DATABASE_URL`, `DB_USER`, `DB_PASSWORD` and the TLS settings required by your provider. Use a separate database for production. Check the HTTPS `/health` endpoint before connecting the frontend.
2. Import the repo into Vercel. Set **Root Directory** to `Website` and **Framework Preset** to Vite. In Environment Variables, set `JAVA_API_URL` to the HTTPS origin of the Java service, for example `https://api.example.com`. Do not add `/api` to the end of the origin.
3. Deploy. `vercel.ts` forwards `/api/*` and `/health` to Java. React routes such as `/checkout` and `/account` can be opened directly thanks to the SPA configuration.
4. Open `/health` on the Vercel domain. Then test sign-up, login, catalog loading, and returning to checkout through a direct link.

## Connect VietQR through payOS

Set the following variables on the **Java** service.

| Variable | Value |
|---|---|
| `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY` | Credentials of your payOS payment channel |
| `STORE_URL` | HTTPS origin of the Vercel frontend or the store's domain |
| `USD_VND_RATE` | VND per 1 USD, configured by the store. The catalog is currently priced in USD, while VietQR codes receive VND. |

In the payOS dashboard, register the webhook `https://<java-domain>/api/payments/payos/webhook`. The API reads prices from MySQL, calculates the order total, stores a fixed VND amount and creates the QR code. Checkout confirms payment only when Java verifies the amount, order code, payment code and status with payOS. Webhook retries record only one transaction.

The integration point is `PayOsClient.java`. The routes that create and look up payment links, and the webhook, are in `PaymentApi.java`. To change payment gateways, edit these two files. The frontend pages keep calling `/api/orders/{id}/payment`.

To use the forgot-password feature, configure SMTP with the `SPRING_MAIL_*` variables and `MAIL_FROM` listed in `.env.example`.

## Verification

- Frontend: `npm run build`, `npm run lint`, `npm test`.
- Backend: `mvn package` and `GET /health`.
- After configuring the payment channel, test a real transaction made by the store owner and confirm that the webhook recorded the full amount before opening checkout to customers.