# Smoke Test Checklist

Smoke testing answers a single question: **is this build stable enough to start deeper testing on?** If smoke fails, the build is rejected and sent back to dev — no regression run, no exploratory time wasted.

Target run time: **15–20 minutes**.

## When to run

- After every deployment of a new build to the QA environment
- Before starting a regression cycle
- After a hotfix is deployed to staging

## Browsers

Run on Chrome (latest) only for speed. Cross-browser is part of regression, not smoke.

---

## Checklist

### App loads and core pages render

- [ ] Home page loads at `qa.shopeasy.test` within 5 seconds
- [ ] No console errors visible in DevTools
- [ ] Header, footer, and primary navigation are rendered
- [ ] Static assets (CSS, images, fonts) load without 404s in the Network tab

### Authentication

- [ ] Can log in with `qa+returning@shopeasy.test` / `Test1234!`
- [ ] After login, the header shows the user's name
- [ ] Can log out; cookie `seid` is cleared
- [ ] Login with a wrong password shows the generic error

### Product discovery

- [ ] Catalog page lists products with images and prices
- [ ] Search for `blue` returns at least one product
- [ ] Product detail page loads when a product card is clicked

### Cart & checkout

- [ ] Can add a product to the cart from the product detail page
- [ ] Cart badge in the header updates
- [ ] Cart page lists the added item with correct quantity and price
- [ ] Can proceed to checkout (no error reaching the shipping step)
- [ ] Can complete a guest checkout with Stripe test card `4242 4242 4242 4242`
- [ ] Order confirmation page displays an order number

### Account

- [ ] Logged-in user can open `/account/orders` and see their order history
- [ ] User can update their saved address

### APIs (1-minute smoke via Postman)

- [ ] `GET /api/v1/health` returns `200` with `{ "status": "ok" }`
- [ ] `POST /api/v1/auth/login` with valid credentials returns `200` and a JWT
- [ ] `GET /api/v1/products?limit=1` returns `200` with at least one product

---

## Exit decision

- **All boxes ticked:** smoke passes; proceed with the planned test cycle.
- **Any box fails:** smoke fails; reject the build, file a P1 bug, and notify dev lead and QA lead in the team channel.
