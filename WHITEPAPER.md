# RunCommons: An Open Cloud for AI Agents

Whitepaper · Discussion draft 0.2 · 31 December 2026

> An agent should be able to change where it works without changing who it works for.

## Abstract

Cloud computing let developers put software to work without first buying servers. We believe the **sandbox runtime** can play the same role for personal agents. A sandbox is a temporary place to run software under agreed limits. An agent should be able to find one when the job calls for it, use it and give it back.

The harder question is who gets to decide where the work goes. If every skill depends on a single cloud, whoever controls that cloud can decide which skills travel, which machines count and which specialists get to serve a customer.

We propose a **portable work order** that people, agents and independent providers can honor without relying on the same platform. In RunCommons, a *run* is one authorized use of a workspace. The *commons* is the set of rules that lets independently operated workspaces serve the same agents. The machines remain under their owners' control.

Our purpose is to make a wider world of computing available to someone with a phone, while leaving the people who supply it free to choose the work. We would judge our success by how much useful work could continue without us.

## 1. A question on the way to the airport

A shop owner has just changed a shipping rule. On the way to the airport she sends her agent a message:

> Before the sale starts, check whether my US store shows the same total on a phone and a laptop. Show me what you see.

Next time she might send a reusable skill that describes the comparison. Either way, she makes a separate decision about authority. For this check she approves a US browser and sets a spending limit. Testing two screen widths on her public test store is enough; she doesn't need two physical devices. Five minutes. No sign-in, no purchase.

She puts the phone in her pocket.

Her agent may know exactly how to compare two pages. That knowledge gives it neither a browser in the right place nor grounds to trust what the browser reports. A better model alone will not supply either.

A large retailer might maintain a testing lab. For a small shop that needs this check a few times a year, the cost of arranging the work can exceed the cost of doing it. The shop goes into the sale without knowing.

At the other end of the exchange, a university lab might gladly lend its machines to a public accessibility project on weekends. It would quite reasonably decline to run arbitrary commercial software on the campus network. An invitation to contribute a whole computer on someone else's terms loses the hours the lab would have offered on its own.

These are two sides of the same opportunity: **borrow a capability without buying a computer; offer a capability without surrendering one.**

## 2. The missing charging station

In the early days of electric cars, a single dependable charger halfway to a driver's hometown could change the decision to buy a car. Another hundred chargers near home might make no difference.

The driver needs to know whether the station works with the car, whether it is open and what the stop will cost. The station owner needs drivers who can find it and settle the bill. The [Open Charge Point Interface](https://evroaming.org/ocpi/) illustrates how different operators can cooperate without one company owning every station.

For an agent, using the owner's computer is like charging at home. If it works, there is no reason to sell a remote run. The wider network earns its place on the journeys that would otherwise be out of reach.

The analogy has a limit. A minute of computing on one machine is rarely interchangeable with a minute on another. A browser in the right country can still see the wrong storefront. A machine well suited to testing public software may be entirely unsuitable for reading a private contract.

So instead of counting machines, ask: **Which jobs became possible today?**

## 3. Why a commons?

A single cloud could do the shop owner's job beautifully. It might be the best place to start. The problem appears the morning that cloud stops serving her region. She still has the skill. Does she also have a record of what was authorized, what happened last night and whether she has already paid?

If the answers live only in a vendor's dashboard, another provider can sell her a new browser but cannot safely take over the assignment. Even an agent that knows how to talk to both vendors is stuck.

The [Ethereum whitepaper](https://ethereum.org/whitepaper/) asked what many applications could build on a shared foundation for expressing rules. For work in the world, we draw the boundary differently. The parties need a common understanding of the assignment and its consequences. They have no general need for everyone maintaining a ledger to repeat a browser visit or see its contents.

An open agreement gives a local cooperative a way to offer a rare machine without building a consumer app. It gives the author of a useful skill a way to reach people outside one cloud. It lets a customer keep a trusted agent while choosing a different place to work. A commercial cloud can participate on exactly those terms.

### What travels with the work

The shop owner sets a purpose and limits. Her agent looks for suitable offers across independent providers, compares the evidence they can supply as well as the price, and chooses only among those she permits. Each provider can decline. Their agreement cannot grant rights over anyone else's systems.

Before the run, the parties agree on what would count as a result. For this shop, the agent must hold the item, quantity, postal code and shipping method constant. The provider must establish where the browser ran, and the store must independently show which market it served. Two screenshots alone cannot answer both questions.

Suppose the totals differ by exactly the shipping fee. The agent can show the images and flag the difference. It cannot infer the cause from that coincidence. Under a deal to buy a complete report, a well-supported finding that the totals match earns the same price. An unsupported guess earns nothing. A provider selling browser time instead would be offering a different bargain.

At the end, the agent returns the workspace. The customer keeps the result and a receipt recording what was accepted, which permissions ended and what remains unpaid or uncertain. Together with the original terms, that history makes the order portable. A replacement can quote for the remaining work without inheriting the first provider's right to collect.

**Authority can only narrow as work changes hands.** A second agent cannot place an order the first was forbidden to place. A permitted read-only check might be repeated elsewhere. An action that may already have changed the outside world must be accounted for before anyone tries again.

## 4. What else could an agent borrow?

Consider a neighborhood group preparing a public events calendar. Its agent borrows a sandbox to turn public notices into a weekly timetable. The run lasts minutes. The project lasts years.

With separate permission, the agent might find a service willing to issue a project email address for corrections. Permission to receive mail does not authorize sending replies in the group's name. The group chooses who can read the inbox and how long to keep it. The address can survive hundreds of short-lived workspaces without any of them acquiring permanent access to the mail.

This is why we start with the runtime. It is where the agent can bring tools together to do a particular job. Each additional service has its own purpose, lifetime and terms. Keeping a computer running indefinitely should not be the price of keeping an address.

Now imagine the group hires an accessibility specialist. Its proprietary agent tests the public calendar with a screen reader. Another organization's agent reproduces a reported failure on a different system. Each can work in a separate sandbox, present evidence and settle its part of the order without handing over its private methods. The group can replace the tester without replacing the publisher.

A small team could charge for one thing it does well. A volunteer group could offer the same work to a cause it cares about. Neither would have to build the entire publishing service to take part.

## 5. Permission to spend

“Check every Friday” sets a schedule. It says nothing about money. The owner can authorize spending for one job or set a ceiling for a period. For example, she might grant her agent a **revocable monthly spending limit of 10 USDC**. The unused portion is never charged. This is an illustration, not a suggested amount, a deposit or a monthly fee. A merchant's subscription is a separate purchase under that merchant's renewal terms.

The limit applies across all agents and suppliers working under that permission. Pending charges count until resolved. If the agent cannot establish what is left, it must stop. A service the owner trusts must enforce the limits and deadline even while her phone is offline. Revoking future authority does not reverse a completed payment.

Finding a workspace is a question for the network of providers. Settling a bill is a separate choice. Parties might use invoices or a shared ledger. [pay.sh](https://github.com/solana-foundation/pay) and [Solana Subscriptions](https://github.com/solana-foundation/subscriptions) are candidates for payment and authorization. We assume neither a built-in budget spanning merchants nor that every purchase can proceed without further confirmation.

A transfer can settle a debt. It cannot establish that a browser saw the right page.

## 6. Who can say no?

Only people authorized to offer a machine may do so. They choose the projects, hours and limits, and can stop participating. A donated weekend must never quietly become commercial inventory. Community machines are not a source of residential network access.

Hosts need protection from the work. Customers need protection from the host. **These are different promises.** For example, [Firecracker's security model](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md#threat-containment) trusts the host. Closing a sandbox cannot prove that nobody read its contents.

We would start on unfamiliar community machines only with reviewed public programs, synthetic inputs and public outputs. Keep original prompts, private files and lasting credentials off those machines. If the operator must not see the work, keep it on trusted infrastructure or require independently verified protections appropriate to the task. Otherwise decline. Even on a suitable host, release only what the run needs.

The customer chooses where lasting results live. Temporary access must be revoked, the workspace terminated and the old lease checked. A missing confirmation stays visible. A customer's workspace must never become the next tenant's template. Prompts, files, screenshots and browsing histories do not belong on a public ledger. Even payment metadata can reveal a relationship.

Communities should be able to adopt stricter rules, challenge exclusions and propose changes to public, versioned terms. Changes must not rewrite an accepted order. Where a dispute needs independent judgment, agree in advance on a reviewer, a deadline and an appeal route. Pay for the review, never for a favorable verdict.

### The exit test

Take the founding operator offline. Can a customer bring a receipt to an independent reviewer, establish what is still owed, get a fresh quote and complete the next order without our permission?

A thousand machines behind our indispensable directory would still leave one party in control.

We propose measuring **coverage** on a fixed set of representative requests: what share finish on time, within budget and with the agreed evidence? To measure **independent coverage**, repeat the exercise without the operator that served the most requests. Keep the same denominator, including requests that attracted no suitable offer. Disclose shared dependencies in discovery, execution, verification and settlement. Two brands reselling the same indispensable service are not two independent routes.

## 7. Three stages of a common cloud

These are reasons to take the next step, not a release calendar.

**I. A choice of workplaces.** Begin with one recurring need, such as the store check. Let two independent operators interpret the same order. Compare the experience with using one cloud directly. The first milestone is a shop owner who comes back of her own accord because she can put her phone away and trust the agent to stop when the evidence falls short.

**II. A reason to stay.** Operators need a reason to keep a scarce route open. Some may earn fees for accepted work or agreed availability. Sponsors may support public projects; others may donate time. Count customer payments, subsidies and gifts separately. A paid route is worth expanding when repeat demand covers its real costs, including failures, and both sides can reconcile a disputed bill after a disconnection.

**III. Cooperation without a permanent gatekeeper.** Independently owned agents commission and settle work with one another. Communities govern their own resources and can choose different directories and reviewers. The milestone is a joint assignment that survives a participant's departure without expanding anyone's powers, followed by a successful exit test for the founders themselves.

## What we have tested

These are limited project observations, not independent benchmarks or a working market.

- **Execution alone.** Two E2B Embed sandboxes on the same non-US host, with internet access disabled, computed the same total from synthetic inputs. Both were terminated and their old leases became inaccessible. A US-only request was declined. No US storefront visit, mobile comparison or screenshots were demonstrated.
- **Payment and authority separately.** A market-data purchase with valueless test funds returned a confirmed payment. A separate local simulation of the Solana subscription program distinguished revoking an allowance from canceling a plan at period end. Neither paid a compute provider.
- **One combined attempt.** A quote was tied to a remote task. The payment attempt timed out without enough information to establish settlement. The controller rejected a duplicate submission and dispatched no work. Settlement remains unknown.

We have yet to demonstrate paid execution on a single completed order. Until the original payment can be reconciled after a disconnection, an unattended retry risks charging twice. We have also not demonstrated confidential execution on an unfamiliar host or a network independent of its founders.

## An invitation: take the next turn

The first thing we can share is a question worth answering. [Open a GitHub Issue](https://github.com/archclaw/runcommons/issues) with a title like **“Can a screen reader read our library timetable in date order?”** Use only public or invented material. No device to lend, wallet or programming experience is required.

If this is your problem, describe what you do by hand today, what would convince you and one thing your agent must never do. For example: “Read the events in order. Show me the first mismatch. Don't edit the page.”

If you have permission to offer a workspace, reply with the part you could cover and where you would draw the line. Perhaps your lab can test a public sample on Saturdays but cannot handle patron records. An honest refusal tells everyone where coverage ends.

If you build agents or services, write the handoff you would accept from someone else's agent. What would a second tester need to pick up the job without access to the library's account? Your answer may reveal a service you could offer independently.

If you use assistive technology, review results or organize a community, give the thread a counterexample. A beautiful screenshot can hide a scrambled reading order. Say what evidence would expose it and who should bear the cost of an inconclusive run.

The aim of the relay is a case two strangers can judge the same way before anyone rents a machine. No one needs to connect a device or send money to take part.

The day those strangers complete useful work through RunCommons without either becoming our customer will be a milestone worth celebrating.
