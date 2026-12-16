# Logan Hartman

**Design Engineer, Product Engineer, and Technical Founder**

**Red Eye Tickets FY2026 (Oct 2025–Sep 2026):** $1.5M+ in ticket sales volume, 31.7K+ completed orders, and 20.7K+ users.

I’m the co-founder and CTO of **Red Eye Tickets** and its sole technical contributor. I rebuilt our WordPress MVP as a **React frontend, Rails API, and PostgreSQL application** supporting event discovery, ticket sales, a custom Authorize.Net payment integration, admissions, producer sales analytics, and accounting workflows for payout reporting and payment reconciliation. Working directly with producers and operations staff, I take the product from discovery and design through implementation, testing, deployment, and ongoing support.

I design web experiences and build the systems behind them. My work spans Broadway production websites, 3d tooling for researchers, and the ticketing platform I co-founded, with attention to typography, motion, and how an interface responds and feels.

## What I build

- **Interfaces and interaction:** Responsive React interfaces for multistep checkout, interactive seat maps, and event management, with reusable components, shared application state, and custom CSS and JavaScript animation.
- **Inventory and reservations:** General-admission and seat-level inventory using expiring holds, database transactions, and PostgreSQL row-level locking to coordinate concurrent requests. Server-side validation enforces availability, sales windows, and access rules.
- **Payments and recovery:** Authorize.Net, Apple Pay, and Google Pay checkout with order-bound idempotency, persisted order snapshots, integer-cent calculations, and webhook processing. Reconciliation handles uncertain payment outcomes; refund and void workflows keep financial records and ticket inventory aligned.
- **Tickets and operations:** QR ticket issuance, mobile ticket presentation, and check-in with duplicate-scan feedback, alongside producer tools for event setup, pricing, sales reporting, refunds, and permissions.
- **Role-based access:** Built React interfaces that show controls based on the user’s permissions, with Rails enforcing access to the underlying data and actions.
- **Testing and production:** Automated coverage for business rules, APIs, and user journeys, supported by background jobs, CI, monitoring, and deployment checks. I trace production failures across the application and its integrations, then turn those findings into fixes, regression tests, and better diagnostics.

## Core tools

- **Frontend:** React, Redux Toolkit, JavaScript, HTML, CSS, GSAP
- **Backend and data:** Ruby, Rails, REST APIs, PostgreSQL, Solid Queue
- **Testing and delivery:** RSpec, Jest, Playwright, GitHub Actions, Render

## Selected work

- **[Red Eye Tickets](https://spotlightnyc.com/homepage-redeye.html):** Interactive portfolio studies of ticketing, checkout, seat selection, reporting, and event operations.
- **[CATS: The Jellicle Ball](https://spotlightnyc.com/homepage-cats.html):** A Broadway campaign website developed with the design and marketing teams, combining responsive layouts and custom motion.
- **[WANTED](https://spotlightnyc.com/homepage-wanted.html):** Design and frontend development for a Broadway production website.
- **[Form / Motion](https://spotlightnyc.com/homepage-motion-studies.html):** Web experiments exploring interaction and animation.

## Connect

[Spotlight](https://spotlightnyc.com/) · [LinkedIn](https://www.linkedin.com/in/logan-hartman4104/)
