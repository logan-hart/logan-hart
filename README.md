# Logan Hartman

**Design Engineer, Product Engineer, and Technical Founder**

I design responsive interfaces and build the APIs, data models, and operational tools behind them. I care about typography, motion, and how an interaction feels, alongside what happens when a request fails, inventory changes, or someone needs help completing a purchase. My work spans Broadway production websites, interactive web experiments, and the ticketing platform I co-founded.

I’m the co-founder and CTO of **Red Eye Tickets** and its sole technical contributor. I rebuilt our WordPress MVP as a custom **React frontend, Rails API, and PostgreSQL application**, connecting event discovery, general-admission and reserved-seat sales, checkout, digital tickets, and admission at the door.

My work runs from product discovery and interaction design through implementation, testing, deployment, and production support. I work directly with producers and operations staff, using their day-to-day experience to refine the product and understand where the underlying systems need to improve.

## What I build

### Interfaces and interaction

I build responsive React interfaces, reusable components, and application state for workflows such as multistep checkout, interactive seat selection, and event management. I use CSS, JavaScript, and GSAP to shape motion and transitions, with attention to timing, typography, layout, and how interactions adapt across screen sizes.

### Ticketing, reservations, and inventory

I work with both general-admission quantities and individual seat assignments. Temporary holds, expiration, database transactions, and PostgreSQL row-level locking coordinate competing requests for inventory. Sales windows and availability are validated on the server and rechecked before checkout.

Producer controls include ticket tiers, pricing, quantities, sales windows, arrival restrictions, and access codes. These settings connect to the same availability rules used during purchase.

### Payments and order consistency

My checkout work includes Authorize.Net, Apple Pay, and Google Pay, along with the application logic that connects a payment to an order and its tickets.

I use order-bound idempotency, persisted order snapshots, integer-cent calculations, webhook processing, and reconciliation to handle retries and uncertain payment outcomes. That work includes recovery when a request times out or payment and application records need to be brought back into agreement, plus refund and void workflows that account for changes to ticket inventory.

### Digital tickets and admissions

I build the workflows between ticket issuance and entry: QR tickets, mobile ticket presentation, scanning, and check-in feedback. That includes handling already-checked-in tickets, refreshing admission state, and giving door staff clear information during a busy event.

### Producer and operations tools

I turn event setup, sales reporting, refunds, and account permissions into interfaces for the people running events. These tools connect buyer-facing behavior to the operational work behind it, helping staff understand an order, investigate a problem, and take the appropriate action.

### Testing and production operations

I write tests around business rules, API behavior, and complete user journeys using RSpec, Jest, and Playwright. I use background jobs for asynchronous processing and recovery, and maintain CI, monitoring, and deployment checks.

Production support is part of the work: tracing failures across the frontend, API, database, payment processor, and job queue, then turning those findings into fixes, regression coverage, and better diagnostic tools.

## Core tools

- **Frontend:** React, Redux Toolkit, JavaScript, HTML, CSS, GSAP
- **Backend and data:** Ruby, Rails, REST APIs, PostgreSQL, Solid Queue
- **Testing and delivery:** RSpec, Jest, Playwright, GitHub Actions, Render

## Selected work

- **[Red Eye Tickets](https://spotlightnyc.com/homepage-redeye.html):** The event-commerce platform I built and operate, with interactive portfolio studies covering ticketing, checkout, seat selection, reporting, and event operations.
- **[CATS: The Jellicle Ball](https://spotlightnyc.com/homepage-cats.html):** A Broadway campaign website developed with the design and marketing teams, combining responsive layouts, custom motion, and frontend implementation.
- **[WANTED](https://spotlightnyc.com/homepage-wanted.html):** Design and frontend development for a Broadway production website.
- **[Form / Motion](https://spotlightnyc.com/homepage-motion-studies.html):** Web experiments exploring interaction, animation, and the relationship between movement and interface behavior.

## Connect

[Spotlight](https://spotlightnyc.com/) · [LinkedIn](https://www.linkedin.com/in/logan-hartman4104/)
