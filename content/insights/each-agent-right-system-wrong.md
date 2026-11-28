---
title: Each agent right, the system wrong
date: 2026-12-01
issue: 2
summary: AI agents that each do their own job well can still make expensive mistakes together. In operations, the design problem sits between the agents, at the shared event they all touch.
linkedin:
---

Most public talk about AI agents in operations judges them one at a time. Does the care agent resolve the contact? Does the network agent clear the alarm? Those are fair questions. Once a second agent touches the same customer, though, they stop telling you much about whether the operation as a whole is getting better.

## Right locally, wrong in total

In an opinion piece for RCR Wireless in November, Kuljesh Puri of Persistent Systems walks through a metro fibre cut. The network agent reroutes traffic within seconds. The customer care agent has no idea the fix has happened, so it issues service credits and books technicians. A day later the capacity planning agent sees the rerouted load, reads it as new demand and flags an upgrade. Each agent was correct within its own view, and the operator still paid for credits and site visits that nobody needed.

Puri's firm sells the kind of integration work his article recommends, so read his conclusions with that in mind. The scenario itself will be familiar to anyone who has sat through an incident review. No single component failed. The failure lived in the gaps between them.

## Why automation removes the glue

Agents change two things about how work gets coordinated: speed and isolation.

When people did these jobs, a lot of coordination happened without anyone designing it. The care team lead heard about the outage in the corridor, or someone in the network operations centre picked up the phone before the credits went out. Nobody wrote that coordination into a process map, which is why it disappears when you automate each role on its own. An agent also acts in seconds, long before anyone would have picked up the phone. My view is that many multi-agent problems in operations come down to this. We automated the jobs and deleted the conversations that held them together.

Each agent is also usually built by a different team, against a different backlog, reading a different source of truth. Inventory systems and customer records rarely describe a service the same way, a point Puri makes as well. Two agents can look at the same fault and have no reliable way of knowing it is the same fault.

## The value shows up at the join

Much of the industry is past the pilot stage. GSMA Intelligence reported in October 2026 that two thirds of the AI deployments it tracks across the telecoms sector are now live. Live deployments are where interactions between agents start to cost real money.

TPG Telecom in Australia offers a useful example from the other direction. Speaking at a vendor conference in Melbourne in November, Gaston De Arriba, its general manager of technology operations, described agents that pull together what several AI systems collect from network performance, KPIs, incidents, changes and complaints, so that a call centre agent can tell a customer what is wrong and what is being done about it. He said churn fell by around 40 percent in the customer cohorts where this was used, and that inbound calls dropped as a side effect. Those are company-reported numbers without a published method, so I treat them as a signal of direction rather than proof. What interests me is where the value came from. It came from correlating what separate agents already knew, which is work done at the join between them.

## Nobody owns the join

Organisations tend to ship their own structure. Melvin Conway made the observation in 1968: the systems a group designs mirror the way that group communicates. Agent programmes follow the pattern closely. There is an owner for the care agent and an owner for the network agent, each with a backlog and a dashboard of their own. The moment the two act on the same customer usually belongs to nobody, because no team sits there.

## What I would design for instead

What follows is opinion, and it is where I would start. Make the operational event the unit of design. A fibre cut, a failed order or a billing dispute should exist as one shared record that every agent reads before it acts and writes to after it acts. If the care agent can see that traffic was rerouted ten seconds ago, it does not need to be clever to avoid issuing credits.

Agree what a customer and a service mean before you scale what agents do to them. This is unglamorous data work and it rarely makes a steering committee slide, yet it decides whether two agents can recognise that they are working on the same problem.

Give the join an owner. Someone has to be accountable for what happens when two agents disagree or act on the same thing, with the authority to change both. In most organisations this will feel like a new role. I suspect it is closer to an old one that vanished when the corridor conversations stopped.

Measure joint outcomes. Resolution rate per agent can keep looking healthy while cost per incident rises. Puri suggests leaders ask how many decisions their agents get right together, rather than how many agents are in production. I would go further and track end-to-end cost and customer impact per incident, across every agent that touched it.

Next time your steering group reviews agent performance, ask who owns the moment two agents act on the same customer at once. If the answer takes more than a few seconds, that is your next piece of work.

---

## On the radar

Orange has started rolling out AI agents for billing and account queries across its consumer and business operations in more than 26 countries, IT Brief reported in November 2026. Each agent is configured separately, with limits on which subjects it may address and on how much it may cost to run. Answers are drawn from billing records, tariffs and internal policies rather than a model's general knowledge, and the stated aim is that every response can be traced to a specific bill, tariff or policy. The system is live in several countries, with further expansion planned based on results.

For anyone running AI in operations, two choices stand out. Cost is set as a per-agent limit at design time, instead of being discovered on the monthly invoice. Traceability is defined against the business record a customer would dispute, which is a sensible standard in billing, where an unsupported answer quickly becomes a complaint or a regulator's question.

The coverage does not say how those per-agent limits behave when a conversation moves between a sales agent and a support agent. That handover is the question I would ask first.

Source: [Orange deploys AI agents for billing support queries, IT Brief UK, November 2026](https://itbrief.co.uk/story/orange-deploys-ai-agents-for-billing-support-queries)

---

## From the logbook

Not from my own logbook this month, but a story well known in aviation. On 23 July 1983, Air Canada Flight 143, a Boeing 767 flying from Montreal to Edmonton, ran out of fuel in flight.

The 767 was one of the first aircraft in Canada to work in metric units. The fuel quantity computer was not working, so the fuel was worked out by hand, using a conversion factor in pounds per litre where the aircraft needed kilograms per litre. Every figure on the paperwork looked plausible. The aircraft left with about half the fuel it needed.

The fuel ran out near Red Lake, Ontario. The crew glided the aircraft, with no engine power, to an airstrip near Gimli, Manitoba, and everyone survived. Investigators later pointed to errors, insufficient training and inadequate procedures, not to a single person.

The arithmetic was right. The unit everyone assumed was not. My takeaway: before you connect two systems, or two agents, agree on the nouns and the units. A definition nobody wrote down is how a correct calculation produces a wrong answer.

Source: [CBC Archives, "When a metric mix-up led to the Gimli Glider emergency"](https://www.cbc.ca/archives/when-a-metric-mix-up-led-to-the-gimli-glider-emergency-1.4754039)

---

### Sources

- Kuljesh Puri, ["Telecom's next AI gains will come from agents that work together (Reader Forum)"](https://rcrwireless.com/20261112/reader-forum/telecoms-next-ai-gains-will-come-from-agents-that-work-together-reader-forum), RCR Wireless News, 12 November 2026
- Ry Crozier, ["TPG Telecom wants customer-triggered AI agents"](https://www.itnews.com.au/news/tpg-telecom-wants-customer-triggered-ai-agents-630291), iTnews, 12 November 2026
- GSMA Intelligence, ["Telco AI: State of the Market, Q3 2026"](https://www.gsmaintelligence.com/research/telco-ai-state-of-the-market-q3-2026), October 2026 (public summary)
- Karen Joy Bacudo, ["Orange deploys AI agents for billing support queries"](https://itbrief.co.uk/story/orange-deploys-ai-agents-for-billing-support-queries), IT Brief UK, 9 November 2026
- Melvin E. Conway, "How Do Committees Invent?", Datamation, April 1968
- CBC Archives, ["When a metric mix-up led to the 'Gimli Glider' emergency"](https://www.cbc.ca/archives/when-a-metric-mix-up-led-to-the-gimli-glider-emergency-1.4754039)
