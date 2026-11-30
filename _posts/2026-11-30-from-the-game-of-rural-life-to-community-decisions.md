---
layout: post
status: brainstorming
title: "From the Game of Rural Life to the Science of Community Decisions"
date: 2026-11-30
author: Jason Kronemeyer
categories:
  - Connected Data Intelligence
  - Community Data Science
  - Rural Digital Opportunity
tags:
  - Connected Data Intelligence
  - DOIN
  - data modeling
  - network science
  - game theory
  - systems thinking
  - rural broadband
  - community decision-making
  - provenance
excerpt: "Data modeling tells us what exists, network science reveals how it is connected, game theory helps us examine interdependent choices, and systems thinking helps communities explore what happens next."
---

![IMG_4317](/assets/images/IMG_4317.png)

Communities know a great deal about themselves. Residents know which organizations people trust, which roads fail in winter, where cellular service disappears, which families lack reliable broadband, which institutions cooperate, who can get something done, and where help becomes difficult to find. Yet much of that knowledge is distributed across people, organizations, records, conversations, and lived experience. The challenge is not simply gathering more data. It is finding ways to represent what a community knows, understand how its parts are connected, examine the choices available to people and institutions, and learn what happens when those choices change the system.

That challenge sits at an interesting intersection of data science, network science, decision science, and community development. As an organizing framework, we can think about these disciplines as answering a progression of questions. Data modeling helps us describe what exists. Network science helps reveal relationships among those things. Game theory gives us tools for examining situations in which the choices of people and organizations affect one another. Systems thinking helps us consider how those interactions can produce feedback, adaptation, and change over time.

Connected Data Intelligence, as I use the term here, brings these perspectives together around a larger purpose: helping communities move from understanding their conditions toward understanding what they can do.

A 2025 rural-design study provides a useful place to begin.

## When the Research Method Doesn't Work

Jean Hardy, Megan Gleason, and Ava Francesca Battocchio set out to better understand people's experiences with Internet connectivity in rural communities. Their research initially used design probes intended to capture people's experiences and perspectives. Those conventional probes did not work as anticipated. Technical barriers, time constraints, and issues involving trust and the relationship between researchers and participants created difficulties. Rather than treating that failure simply as a problem with participants or abandoning the inquiry, the researchers reconsidered the method itself (Hardy et al., 2025).

Their response was to create a time-bounded, collective, and playful game-based probe. The redesigned approach surfaced nuanced experiences involving community bonds, access to resources, and digital infrastructure. Their work also reflects a broader principle Hardy and other researchers have described as designing "from the rural" rather than simply designing for rural communities. This shifts attention from bringing a predetermined technological or research solution into a rural place toward allowing rural experience, relationships, constraints, and knowledge to shape the design itself (Hardy et al., 2019; Hardy et al., 2025).

This distinction is important. The game developed by Hardy and colleagues is not "game theory" in the mathematical sense. It is a game-based research method. But what an exercise like this can make visible leads to a deeper analytical question. Once we identify people, institutions, resources, relationships, barriers, and opportunities within a community, can we also begin to understand the choices available to them?

That question moves us from describing a community toward understanding community decisions.

## Data Modeling: What Is Here?

The first question sounds deceptively simple: **What is here?**

A community contains people and households, but also schools, libraries, Tribal governments, healthcare providers, businesses, Internet service providers, utilities, nonprofits, local governments, community groups, and informal networks. It contains physical infrastructure such as roads, fiber, towers, buildings, water systems, electrical systems, and transportation networks. It also contains less tangible resources: skills, knowledge, authority, funding, trust, institutional capacity, programs, services, cultural knowledge, and relationships.

Data modeling asks us to decide how these things should be represented. Consider a library. Representing it simply as an organization tells us relatively little. A useful model might also represent its location, service area, staff, Internet connection, devices, programs, community partners, funding sources, patrons, and institutional relationships. Which of those attributes and relationships matter depends on the problem we are trying to understand.

This is why learning data modeling is more fundamental than learning how to create a database table. A data model represents some portion of the world for a particular purpose. Creating one forces us to decide what matters, which attributes describe it, how things relate to one another, and which distinctions are meaningful enough to preserve.

There is an important humility embedded in that process. Our model of a community is not the community itself. It is our representation of it. Evidence helps us evaluate whether that representation corresponds to what we observe, while provenance allows us to preserve where claims and observations came from. As new evidence emerges, the model should be capable of changing.

Data modeling therefore helps us describe the community we think exists. Evidence helps us test and improve that representation.

## Network Science: How Is It Connected?

Once we identify the things within a community, a second question becomes unavoidable: **How are they connected?**

Knowing that a library, school, healthcare provider, Tribal program, broadband provider, and community organization exist does not by itself tell us how the community works. Much of their significance comes from relationships. A library may provide Internet access to residents who lack connectivity at home. A school may supply devices. A healthcare organization may depend on broadband to make certain telehealth services feasible. A Tribal program may connect Elders with services. A community organization may reach people who have little interaction with formal institutions.

Network science provides a way to analyze those relationships. An analytical network represents entities and the connections among them. Those entities might include people, organizations, programs, infrastructure, places, or resources. A person represented analytically as a node, however, should never be mistaken for the abstraction itself. People bring knowledge, history, agency, skills, responsibilities, relationships, and trust. The model remains useful only when we remember what its abstractions represent.

Connections can also mean very different things. A link might represent broadband infrastructure, information exchange, funding, trust, transportation, healthcare referrals, family relationships, institutional partnerships, authority, learning, or the movement of another resource. Depending on the network being studied, concepts such as hubs, bridges, clusters, centrality, paths, and missing or fragile connections can reveal structures that are difficult to see when institutions and resources are considered independently.

This produces an important shift in perspective. A community is not simply a collection of assets. **It can also be understood as a network of relationships among assets.**

A static network map without a model of actor behavior, however, may describe structure without explaining why people or organizations make particular decisions. Network science itself can study dynamic processes such as diffusion and change, but questions involving strategic choices introduce another useful analytical lens.

## Game Theory: What Choices Do We Have?

Game theory studies strategic situations in which the outcome for one participant depends, at least partly, on choices made by other participants. That makes it particularly interesting for community development because communities are full of interdependent decisions.

Formal game-theoretic models require assumptions. Depending on the model, those assumptions may concern participants' preferences, information, incentives, beliefs, rationality, power, and understanding of other participants. Classical models can make strong assumptions about some of these conditions, while behavioral, evolutionary, and other approaches can modify or relax them. In community decision-making, those assumptions need to be made visible rather than treated as facts about how real people necessarily behave.

Consider rural broadband. Suppose a region wants to extend high-quality broadband into areas where network economics make deployment difficult. A Tribal Nation may have one set of resources and responsibilities. A county or township may have another. A school district may be concerned about students without connectivity at home. A healthcare provider may see opportunities for telehealth. A library may provide public Internet access. An electric cooperative may possess useful infrastructure. An Internet service provider needs a sustainable operating model. State and federal programs may make funding available under particular eligibility and compliance requirements. Residents ultimately decide whether the available service provides sufficient value to subscribe.

These participants may all benefit from improved connectivity while having very different incentives, financial resources, information, authority, risks, and time horizons. Their decisions therefore cannot always be understood independently.

The community question changes from **Where should fiber go?** to something much more interesting:

**Under what conditions does cooperation become advantageous for the participants?**

That question connects game theory with practical community-development strategies. Multiple funding sources, for example, can sometimes be coordinated to accomplish something no single program could support alone, but both the terminology and the rules matter. **Braiding** generally refers to using separately tracked funding sources concurrently toward a shared objective, while **stacking or sequencing** can describe using separately tracked sources in sequence. Either strategy requires careful attention to eligibility, accounting, reporting, duplication-of-benefits rules, and the specific requirements attached to each funding source.

Resource pooling offers another form of cooperation. Organizations may contribute infrastructure, expertise, facilities, staff time, data, or other assets toward an outcome that would be difficult to achieve individually. Community anchor institutions can sometimes improve a broadband project's business case by acting as anchor tenants or contributing stable institutional demand, although the actual effect depends on contract terms, construction and operating costs, expected take rates, revenues, and broader market conditions.

Game theory provides a language for examining cooperation, competition, incentives, negotiation, coalition formation, shared resources, public goods, and collective action. It does not establish that real community decision-makers behave as perfectly rational actors. Instead, it gives us models for asking how the choices available to one participant may depend on what others decide to do.

The network helps us understand **who is connected**. Game-theoretic reasoning helps us explore **how interdependent choices might shape what those connected participants do**.

## Systems Thinking: What Happens Next?

Even that is not enough. Community decisions do not occur once and then disappear. Significant interventions can change the conditions under which future decisions will be made.

Imagine that a community successfully expands broadband infrastructure. A library may be able to expand digital-skills programs. Residents may gain greater opportunities to develop digital competencies. A healthcare provider may find additional telehealth services practical. Students may gain more reliable access to educational resources. Some businesses may adopt new tools or reach different markets. Remote work may become feasible for additional households. Demand for connectivity may change. Providers may perceive the market differently. Over time, different investments or services may become possible.

None of these outcomes follows automatically from broadband availability. Connectivity is an enabling condition, not a guarantee of adoption or benefit. Affordability, devices, skills, technical support, relevant services, trust, institutional capacity, and other conditions influence whether infrastructure produces meaningful outcomes.

That qualification is precisely why systems thinking matters.

Systems thinking encourages us to examine feedback effects, delays, dependencies, adaptation, and unintended consequences. Some changes reinforce one another; others produce balancing effects. Some consequences emerge quickly, while others take years to become visible. An intervention that appears successful using a six-month metric can look different after five years. An intervention optimized for one outcome may also create consequences elsewhere in the system.

**Today's outcome becomes part of tomorrow's starting conditions.**

At this point, data modeling, network science, game theory, and systems thinking begin to look less like competing disciplines and more like complementary analytical lenses. The distinctions among them should not be treated as rigid disciplinary boundaries. Instead, they give us an organizing framework for asking different kinds of questions about the same community.

## From Description to Scenario Exploration

Using that framework, we can move through a progression of questions:

**Data modeling asks: What exists?**

**Network science asks: How is it connected?**

**Game-theoretic reasoning asks: What choices are available to participants, and how might those choices depend on one another?**

**Systems thinking asks: What could happen as interactions, feedback, and adaptation unfold over time?**

These questions overlap, but each contributes something useful. Data without relationships can become little more than an inventory. A static network representation without a model of actor behavior may describe structure without explaining decisions. A decision model without sufficient systems context may overlook feedback loops, delays, power differences, or unintended consequences. A systems model without trustworthy observations can become an elaborate representation of assumptions rather than reality.

Together, however, they suggest something more powerful: communities can move from describing current conditions toward systematically exploring possible futures.

For now, **scenario exploration** is the more accurate term. A true simulation would require much more: formalized actors or agents, rules of behavior, variables, parameter values, empirical data, assumptions, calibration, sensitivity analysis, and some form of validation. Simulation may eventually be useful, but communities can gain considerable value before reaching that level of formalization.

The objective is not perfect prediction. Human communities are too complex, contextual, and adaptive for that. A more useful goal is disciplined exploration of possibilities. If these organizations pooled resources, what could become feasible? If this relationship were strengthened, which opportunities might become reachable? If this service disappeared, which groups or institutions would become more isolated? If an intervention occurred here, where else might its effects appear?

At that point, community data becomes more than descriptive. **It becomes a tool for reasoning.**

## Connected Data Intelligence: Closing the Loop

In this article, I use **Connected Data Intelligence (CDI)** to describe an approach that connects data with relationships, meaning, context, evidence, and provenance so those connections can contribute to trustworthy understanding and decision-making. I am not presenting CDI as a universally established academic discipline or settled definition. It is a framework for thinking about how otherwise fragmented observations become more useful when their relationships and origins remain visible.

Within that framework, I propose a learning loop:

**Observe → Model → Connect → Explore Choices → Act → Measure → Learn → Update the Model**

A community observes something about itself and incorporates that evidence into a model. Relationships among entities become visible. Participants explore choices and the constraints surrounding them. Someone acts. Outcomes are measured. New evidence emerges, and the model changes.

The changed model may reveal relationships that were previously invisible. Those relationships may make different choices possible, which generate additional outcomes and evidence. The cycle begins again.

The goal is not to build a perfect model of a community. **It is to create a process capable of learning with the community**, while preserving enough provenance for people to examine where claims, observations, and recommendations originated.

## From CDI to DOIN

I see the **Digital Opportunities Intelligence Network (DOIN)** as one potential implementation of this idea.

DOIN is therefore best understood here as a design vision rather than an already established decision system. It should not simply become another directory of community resources, nor should its ambition stop at creating a knowledge graph. Those capabilities can provide important foundations. The larger opportunity is to develop an evidence-backed community learning and decision-support infrastructure.

At one level, DOIN might answer a straightforward question: **What resources do we have?**

A richer implementation could eventually help communities ask: **Who is connected to whom? What resources and information move through those relationships? Where are the gaps, hubs, and bridges? What constraints affect different participants? Where do incentives align or conflict? What could become possible if several participants cooperate? What else in the system might change if we intervene here? What evidence would tell us whether an intervention worked?**

Those questions progressively move us from information toward intelligence.

They also reinforce why provenance matters. A recommendation becomes more useful when people can inspect the evidence, assumptions, relationships, and reasoning behind it. If DOIN eventually helps communities evaluate possible interventions, people should be able to determine why the system represents a particular relationship, where a claim originated, whether the underlying evidence is current, what uncertainty surrounds it, and which assumptions influenced an analysis.

The purpose is not to replace community judgment with an algorithm. It is almost exactly the opposite. **The purpose is to give communities better ways to see the evidence, relationships, constraints, and possibilities surrounding decisions that remain theirs to make.**

## From Knowing to Doing

There is something fitting about arriving here through a research method that did not initially work.

Hardy, Gleason, and Battocchio found that their original design probes were not adequately capturing rural people's lived experiences of connectivity. Rather than forcing the community to fit the method, they adapted the method. Their subsequent game-based approach surfaced nuanced experiences involving community bonds, access to resources, and digital infrastructure (Hardy et al., 2025).

That lesson extends beyond research design. Communities contain enormous amounts of knowledge that conventional datasets frequently fail to capture. They contain formal infrastructure and informal relationships, measurable resources and accumulated experience, institutional authority and personal trust. The challenge is to make enough of those things visible and connected that people can reason about them together without stripping away the context that gives them meaning.

Data modeling gives us a way to represent what is there. Network science helps us investigate relationships and structure. Game theory provides tools for examining strategic and interdependent choices. Systems thinking reminds us that actions can change the conditions under which subsequent choices are made. Connected Data Intelligence, as proposed here, brings those perspectives into a continuous process of observation, understanding, action, evidence, and learning.

That leads to a different vision of what community data science can be. Its purpose is not simply to know more about communities. It is to help communities better understand themselves, recognize their relationships and resources, explore their choices, and learn from what they do.

**Connected Data Intelligence is not only about helping a community understand what it knows. It is about helping a community understand what it can do.**

## References

Hardy, J., Gleason, M., & Battocchio, A. F. (2025). Playing with rural design: Design probe failure & community disconnections. In *Proceedings of the 12th International Conference on Communities & Technologies* (pp. 339–355). Association for Computing Machinery. https://doi.org/10.1145/3742800.3742830

Hardy, J., Phelan, C., Vigil-Hayes, M., Su, N. M., Wyche, S., & Sengers, P. (2019). Designing from the rural. *Interactions, 26*(4), 37–41. https://doi.org/10.1145/3328487
