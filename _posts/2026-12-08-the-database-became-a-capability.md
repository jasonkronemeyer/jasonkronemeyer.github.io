---
layout: post
status: draft
title: "The Database Became a Capability: What AWS and DuckDB Reveal About the Future of Knowledge Infrastructure"
date: 2026-12-08
author: Jason Kronemeyer
description: "AWS's December DuckDB announcements support an earlier architectural hypothesis about portable analytics and agentic queries, while exposing the unfinished work of semantic and community knowledge infrastructure."
categories:
  - digital opportunity
  - data infrastructure
  - artificial intelligence
  - knowledge infrastructure
tags:
  - AWS
  - DuckDB
  - DuckLake
  - Amazon Athena
  - data lakes
  - AI agents
  - community capacity
  - MiGreatDataLake
---

*Follow-up to “AWS, DuckDB, and the Quiet Reinvention of the Data Lake,” published October 14, 2026 [1].*

*AWS's December announcements [3, 4] confirm an important architectural shift I explored in October: analytical computation is becoming more portable, data storage is becoming less dependent on individual database platforms, and AI agents are changing how we think about querying information. But the larger transformation is still ahead of us. Making data easier to query is not the same as making information easier to understand.*

## When an Architectural Hypothesis Becomes a Product Strategy

On October 14, I published an article titled *AWS, DuckDB, and the Quiet Reinvention of the Data Lake* [1]. My argument was that Amazon Web Services' acquisition of DuckLabs deserved attention for reasons extending well beyond database performance. I saw the possibility of a larger architectural transition, one in which durable storage, analytical computation, metadata, and intelligent applications could become increasingly independent of one another.

I was particularly interested in what happens when analytical engines no longer need to be permanent destinations for data. Instead of building increasingly elaborate platforms around the information we collect, what if computation could move toward the data, operate when needed, and then get out of the way? What if the database became less of a place and more of a capability?

That possibility seemed especially significant when considered alongside DuckLake [5], open object storage, and the emerging behavior of artificial intelligence agents. Together, these technologies suggested an environment in which information could remain in open, durable formats while different computational tools accessed and interpreted it as needed.

At the time, I was careful to distinguish my interpretation from an announced AWS roadmap. I was looking at the architectural implications of technologies already emerging and asking where they might lead.

Seven weeks later, on December 1, AWS announced Amazon Athena powered by DuckDB, introduced DuckDB Scales, and outlined plans to extend DuckDB into Amazon EMR and Amazon Redshift [3, 4]. The announcements do not prove every part of my original hypothesis. They do, however, provide substantial evidence that the architectural direction I was describing is becoming an explicit AWS product strategy. More importantly, they help clarify what comes next.

## The Database Is Becoming a Capability

One of the central observations in my October article [1] was that the database no longer necessarily needs to be the destination for information. It can become a capability invoked wherever analytical work needs to happen.

For decades, organizations have built data infrastructure around relatively persistent systems. Data is collected, transformed, moved into analytical environments, and made available through applications, dashboards, and reporting tools. Each layer serves a purpose, but each also introduces operational responsibilities, integration requirements, and dependencies.

DuckDB offered an intriguing alternative because it demonstrated how powerful analytical computation could operate directly over existing data without requiring a conventional database server. AWS's new Athena implementation extends that idea into a managed cloud environment [2].

According to AWS's December announcement [3] and Athena documentation [2], Athena powered by DuckDB allows customers to query information stored in Amazon S3 using DuckDB's analytical engine without deploying or maintaining separate database infrastructure. AWS manages the computational resources and can distribute execution across multiple workers when queries require additional capacity.

AWS has reported performance and cost advantages over certain existing Athena workloads [3, 4]. Those claims should be understood as workload-dependent vendor benchmarks rather than universal outcomes. The more interesting development, however, is architectural rather than numerical.

The same analytical language can now support local development and managed cloud execution [2]. Developers can experiment with data on their own machines and then execute compatible queries through Athena when larger datasets or additional computational resources are needed. The analytical capability becomes more portable across environments and scales.

That does not mean database infrastructure disappears. Athena still depends on managed computational resources, metadata services, permissions, and governance. But the responsibility for operating that infrastructure becomes less visible to the person or application asking the question.

We are not eliminating infrastructure. We are changing how tightly analytical capability must be coupled to the infrastructure that provides it.

## AI Agents Are Changing the Economics of the Query

Another argument I made in October [1] was that AI agents could fundamentally change the economics of analytical infrastructure. Traditional business intelligence systems were largely designed around human patterns of interaction. Someone develops a report, opens a dashboard, runs an analysis, examines the results, and decides what to investigate next.

AI agents can operate differently. An agent attempting to answer a question may first inspect available datasets, discover their structure, examine a few records, test a relationship, compare information across sources, and reconsider its assumptions before producing an answer. That process may require many individual queries, some relatively small and others computationally demanding.

In this environment, the cost and latency of each query become important components of the overall reasoning process. An analytical engine that performs exceptionally well on a single large query may not necessarily be the best architecture for an agent performing dozens of exploratory operations.

AWS's December announcement explicitly recognizes this distinction [3, 4]. The company identifies high-volume and agentic querying among Athena powered by DuckDB's use cases. This is one of the clearest points of alignment with my earlier argument.

The significance of DuckDB is not simply that it can execute SQL quickly. Its lightweight execution model, compatibility with open data formats, and ability to operate across environments make it particularly interesting for computational systems that repeatedly explore information.

AWS has also described distributed execution for DuckDB workloads [2, 3], allowing Athena to spread large queries across multiple workers. That introduces an important possibility: the same analytical approach can support small exploratory questions and much larger investigations without requiring applications to switch analytical systems simply because the workload changes.

For AI agents, that continuity may prove more important than any individual performance benchmark. Yet making it cheaper for an agent to ask questions does not necessarily make the answers more meaningful, reliable, or useful. That leads to the next architectural challenge.

## The Data Lake Was Never the Whole Architecture

My October article explored DuckLake because I was interested in the separation between the physical storage of data and the metadata needed to organize it. DuckLake proposes an approach in which data remains in open files, such as Parquet, while a relational database manages the metadata and transactional information associated with those files [5].

The idea matters because a data lake is not useful simply because it contains information. Someone, or something, must understand what the files represent, which versions are authoritative, how they relate to one another, and how they can be accessed responsibly.

AWS's new Athena implementation reinforces the importance of separating storage from computation. It supports Apache Iceberg v3 and integrates with the AWS Glue Data Catalog [2, 3]. What AWS has not announced, however, is a wholesale adoption of DuckLake as the foundation of its analytical metadata architecture [3, 4].

That is an important distinction between what I anticipated and what has actually happened. The broader architectural separation is becoming more visible, but the specific role DuckLake may play within AWS remains unresolved.

I would not interpret that uncertainty as a contradiction of the original thesis. Rather, it illustrates that several technologies may compete or coexist while addressing different aspects of the same underlying problem. The question is no longer simply which database or table format will prevail. It is how we create an environment in which storage, metadata, computation, and interpretation can evolve without forcing every institution to rebuild its information systems around each technological change.

And that raises a deeper question: what is metadata actually capable of telling us?

## Metadata Is Not the Same as Meaning

A data catalog can tell an application that a dataset exists, where it is located, what fields it contains, and which technical rules govern access. That information is necessary. But it does not necessarily explain what the data means.

Consider a dataset describing broadband availability in a rural community. A catalog might identify geographic boundaries, service providers, advertised speeds, and reporting dates. An analytical engine could query those fields efficiently. An AI agent might compare the results with population estimates, educational attainment, or employment statistics.

But important questions would remain. Does an advertised service location represent an actual household connection? Does availability mean the service is affordable? Are the geographic boundaries consistent across datasets? Were the measurements collected during comparable periods? Does a reported speed reflect real-world performance? Who produced the information, and what limitations should accompany its interpretation?

These are not simply database questions. They involve semantics, provenance, institutional knowledge, measurement practices, and the relationships between information and the world it is intended to describe.

This is where my interest in knowledge graphs, ontologies, and context layers intersects with the evolving data-lake architecture. DuckDB can help us interrogate data. DuckLake and other metadata technologies can help organize the files and transactions that make analytical systems possible [5]. Object storage can preserve information durably. But none of these components, by itself, establishes the meaning of the information being analyzed.

The distinction becomes especially important when AI agents participate in the analytical process. An agent may be able to execute hundreds of queries without human intervention. That does not mean it understands whether two similarly named fields represent the same concept, whether an apparent relationship is meaningful, or whether a particular dataset is appropriate for a decision.

Faster queries can accelerate discovery. They can also accelerate the propagation of misunderstandings. If AI agents are becoming active participants in knowledge work, semantic context and provenance cannot remain optional afterthoughts. They must become part of the infrastructure.

## From Data Infrastructure to Knowledge Infrastructure

This is the transition I believe deserves more attention. For much of the cloud computing era, we have concentrated on building better systems for storing, processing, and retrieving information. We have developed increasingly sophisticated databases, warehouses, data lakes, lakehouses, and analytical services. Those investments have produced extraordinary capabilities. But the existence of more capable analytical systems does not automatically mean that institutions are better equipped to understand their own information.

The progression from data to information, knowledge, and ultimately wisdom requires more than computational performance. Data must be organized. Relationships must be established. Context must be preserved. Sources must be evaluated. Interpretations must be tested. Decisions must account for uncertainty, consequences, and human judgment.

I increasingly think of this as a layered problem. At one level, durable storage preserves the underlying information. At another, metadata systems describe how that information is organized and accessed. Analytical engines provide the ability to interrogate and transform it. Semantic infrastructure helps establish relationships, definitions, and meaning. Knowledge infrastructure brings those capabilities together with provenance, governance, and the institutional context necessary to support trustworthy interpretation.

AI agents may eventually help people navigate these layers more effectively, but they do not eliminate the need for any of them. In fact, greater analytical autonomy makes those supporting layers more important.

This is why I see AWS's DuckDB announcements as significant but incomplete [3, 4]. AWS is addressing a critical part of the infrastructure problem: making analytical computation faster, more flexible, and easier to access. The larger challenge is creating systems that help people and machines understand what the resulting information actually means.

![From Data Infrastructure to Knowledge Infrastructure: A conceptual architecture connecting durable storage, metadata, on-demand analytics, semantic context, and institutional capacity.](/assets/images/database-became-a-capability.png)

*Figure 1. From Data Infrastructure to Knowledge Infrastructure.* This conceptual architecture illustrates the evolution from durable data storage and on-demand analytical computation toward semantic context, trustworthy knowledge, and institutional capacity. Technologies such as DuckDB make data easier to query, while metadata, governance, provenance, and shared meaning help people and AI agents interpret the results responsibly. The next challenge is not simply faster analytics, but turning information into understanding that communities and institutions can sustain.

## Why This Matters for Community Capacity

My interest in these developments is not limited to cloud architecture. The same problems appear in rural communities, school districts, libraries, local governments, community colleges, healthcare organizations, and regional economic development initiatives. These institutions frequently possess valuable information but lack the resources necessary to integrate, analyze, and interpret it.

We often describe that situation as a data problem. Sometimes it is. But it is also a capacity problem.

An organization may have access to broadband maps, workforce statistics, education records, health indicators, infrastructure inventories, and economic development information while lacking the technical staff or institutional processes necessary to bring those resources together. The conventional response has often been to introduce another platform: another dashboard, another portal, another reporting system, another vendor relationship.

Each may solve an immediate problem while adding new responsibilities for integration, training, maintenance, and governance. Over time, the accumulation of specialized systems can become a barrier to the very institutional capacity they were intended to strengthen.

This is where the architectural direction represented by DuckDB becomes especially interesting. If analytical computation can become more portable, if information can remain in open formats, and if metadata and semantic context can be reused across applications, then smaller institutions may be able to develop meaningful analytical capabilities without recreating the infrastructure of much larger organizations.

That is not an automatic outcome of AWS's announcements. Cloud services can reduce some operational burdens while introducing other dependencies. Open formats do not guarantee interoperability. Serverless execution does not eliminate governance requirements. And easier access to analytical tools does not substitute for the people and relationships necessary to interpret information responsibly.

Nevertheless, the direction creates an opportunity. The objective should not be to build miniature versions of hyperscale data platforms inside every community institution. It should be to create enough durable, shared capability that those institutions can understand and act upon the information they already possess. That is a fundamentally different way to think about technology investment.

## The Opportunity for MiGreatDataLake and Regional Knowledge Infrastructure

I see particular relevance for initiatives such as MiGreatDataLake and the broader effort to connect data infrastructure with community development. Imagine a regional information environment in which broadband availability, workforce development, education, healthcare access, infrastructure investment, and economic opportunity could be examined together.

The underlying datasets might remain under the stewardship of different institutions. Some might be publicly available, while others would require carefully managed access. Shared metadata could make appropriate resources discoverable. Open formats could reduce unnecessary conversion and migration. Portable analytical engines could support exploration without requiring every participating organization to maintain its own sophisticated data platform.

Semantic models could help establish relationships between concepts that different institutions describe in different ways. AI agents could assist with discovery, comparison, and exploratory analysis while operating within clearly defined permissions and governance requirements. Human participants would remain responsible for evaluating the meaning, limitations, and consequences of the resulting information.

This is not a description of a completed system or an announced AWS product. It is an architectural direction worth exploring.

The opportunity is to separate the capabilities required for useful knowledge work from the assumption that every participating institution must independently own and operate every component. That approach connects directly to resource pooling, shared services, and the broader question of building community capacity before demanding increasingly sophisticated outcomes.

It also creates an important distinction between technological centralization and institutional collaboration. Shared infrastructure does not have to mean surrendering local stewardship of information. Properly designed, it can allow institutions to maintain responsibility for their data while participating in a larger environment for discovery and analysis.

The technical architecture alone cannot guarantee that outcome. Governance, agreements, trust, and institutional relationships remain essential. But the separation of storage, computation, metadata, and semantics creates more opportunities to design for those responsibilities deliberately.

## The Risk of Replacing One Dependency With Another

There is also a cautionary lesson in the AWS announcements. The increasing portability of analytical computation does not automatically eliminate platform dependence. A system may use open data formats while relying heavily on proprietary identity services, catalogs, access controls, orchestration tools, or cloud-specific execution environments.

A common SQL dialect may reduce some application-level friction without guaranteeing that workloads can move freely between providers. Similarly, an open-source analytical engine operating inside a managed cloud service does not necessarily make the entire service open or independently reproducible.

These distinctions matter, particularly for public institutions and smaller organizations making long-term infrastructure decisions. The objective should not simply be to replace one tightly integrated technology stack with another. It should be to understand which components genuinely benefit from shared standards and portability, which require managed services, and where institutional control must be preserved.

DuckDB's open-source foundations and its expanding role across AWS services are encouraging developments. But architectural openness must be evaluated across the entire system, not inferred from the presence of one open-source component.

The same applies to cost. Lower query costs may make exploration more affordable, but AI agents capable of generating large numbers of queries can also introduce new patterns of consumption. Organizations will still need visibility into usage, budgets, permissions, and the consequences of automated analytical activity.

The database becoming a capability does not mean that capability becomes free of responsibility. It means we have an opportunity to manage those responsibilities differently.

## What I Got Right, and What Remains to Be Seen

Looking back at my October article [1], I see several areas where AWS's announcements strongly support the direction I anticipated [3, 4]. I argued that the significance of DuckDB extended beyond database performance. AWS is now positioning it as a common analytical engine across multiple services.

I suggested that analytical computation would become increasingly independent of persistent database infrastructure [1]. Athena's managed DuckDB implementation demonstrates one practical expression of that direction [2, 3]. I anticipated that AI agents would create new demands for lightweight, iterative analytical execution. AWS has now explicitly identified agentic workloads as a major reason for its DuckDB strategy [3, 4].

And I considered the possibility that DuckDB would become more deeply embedded throughout AWS's analytical ecosystem [1]. The announced plans for Athena, EMR, and Redshift support that interpretation, although the broader integrations remain future work [3, 4].

Other parts of the hypothesis remain unresolved. AWS has not established DuckLake as the foundation of its metadata strategy [3, 4]. The announced Athena implementation relies on established AWS catalog services and supports Apache Iceberg [2, 3]. Nor has AWS demonstrated the complete transition from analytical infrastructure to the semantic and institutional knowledge infrastructure I described.

That distinction is important. I do not see the value of revisiting an earlier hypothesis as declaring victory over a technology prediction. The value lies in identifying which assumptions are becoming more credible, which remain uncertain, and which questions deserve greater attention as the technology evolves.

In this case, the announcements reinforce my confidence in the direction of the analytical architecture. They also strengthen my conviction that the harder and more consequential challenge lies beyond analytical performance.

## The Next Frontier Is Understanding

We have spent decades improving our ability to store information. We have become extraordinarily capable of collecting data, preserving it, distributing it, and processing it at scale. AWS's embrace of DuckDB suggests that we are entering another stage of that evolution, one in which analytical computation becomes increasingly accessible, portable, and responsive to the needs of both people and intelligent software [3, 4].

That is meaningful progress. But it also exposes the limits of treating information infrastructure primarily as a problem of storage and computation.

A faster query does not establish meaning. An open file format does not guarantee interoperability. A shared catalog does not automatically create institutional understanding. An AI agent capable of exploring thousands of records does not necessarily know which conclusions should be trusted. And an organization with access to sophisticated analytical tools does not automatically possess the capacity to turn information into better decisions.

Those are the challenges that come next. For me, the significance of AWS's December announcements is not simply that an architectural hypothesis I explored in October has received substantial support [1, 3, 4]. It is that the underlying transition is becoming concrete enough to ask a more ambitious question.

If storage can become durable and open, computation can become portable and available on demand, metadata can become reusable, and AI agents can help navigate increasingly complex information environments, what should we build on top of those capabilities?

My answer continues to return to knowledge infrastructure. Not another platform for accumulating information, but an architecture for preserving context, connecting relationships, establishing provenance, supporting interpretation, and strengthening the ability of institutions and communities to act on what they know.

That is particularly important in places where the limiting factor has never been a complete absence of data, but the capacity to turn available information into meaningful opportunity.

The database is becoming a capability. **The next challenge is making understanding a capability that institutions and communities can actually sustain.**

## References

1. Kronemeyer, Jason. October 14, 2026. [*AWS, DuckDB, and the Quiet Reinvention of the Data Lake*](https://www.jasonkronemeyer.com/data%20infrastructure/artificial%20intelligence/knowledge%20infrastructure/cloud%20computing/2026/10/14/aws-ducklabs-oped.html). Original architectural argument and predictions.
2. Amazon Web Services. December 2026. [*Use Amazon Athena, powered by DuckDB*](https://docs.aws.amazon.com/athena/latest/ug/use-duckdb.html). Technical documentation for the preview, execution model, formats, and interfaces.
3. Amazon Web Services. December 1, 2026. [*Amazon Athena powered by DuckDB, now available in preview*](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/). Product announcement.
4. Amazon. December 2026. [*AWS goes all in on DuckDB to power analytics for the agentic era*](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries). Strategic context and planned integrations.
5. DuckLake. [*Documentation: Introduction*](https://ducklake.select/docs/stable/specification/introduction). Technical overview of DuckLake's catalog database, metadata, and Parquet data storage.
