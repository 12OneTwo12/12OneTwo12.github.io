---
title: ""
toc: true
---
<style>
.content h2:first-of-type {
  margin-top: 0.5rem;
}
.content p:first-of-type {
  margin-top: 0.5rem;
}
.content p:first-of-type + h2 {
  margin-top: 1rem;
}
</style>
## **Contact**

jji042842@gmail.com · [GitHub](https://github.com/12OneTwo12) · [Blog](https://jeongil.dev/en/blog)

## **Profile**

<!-- PROFILE -->
I'm a DevOps and backend engineer in my fourth year. I replaced a single server running Docker Compose with a Kubernetes and GitOps environment, cutting rollback time from 12 minutes to 2.

I upgraded our production EKS cluster one version at a time from 1.33 to 1.37 and moved Ingress to the Gateway API, measuring request failures on every node replacement and fixing their causes.

On the backend, I built 5 of our 13 microservices, then proposed merging them back into a modular monolith, cutting cluster costs by 36%. I also brought the P95 response time of the apartment complex info API from 4,045 ms down to 50 ms or less.

Before that, at a peer-to-peer lending platform with KRW 2.5 trillion in cumulative loans, I proposed and led the consolidation of settlement logic, cutting average ticket lead time from 4 weeks to 2, and ran Kubernetes infrastructure alone for 7 months in a network-segregated environment.
<!-- /PROFILE -->

## **Skills**

| Skill         |              Experience (Years)               | Description                                                                       |
|:--------------|:---------------------------------------------:|:----------------------------------------------------------------------------------|
| Kubernetes    | `{{< experience-years start="2023-12-01" >}}` | **Certified - CKA** \| Built and operated GKE/EKS, ran NHN Cloud NKS in a network-segregated environment, in-place EKS upgrade 1.33 → 1.37, Gateway API (Istio) migration |
| Terraform     | `{{< experience-years start="2025-07-01" >}}` | Introduced during the data-center-to-AWS move (EC2, RDS, VPC), imported existing resources in 2 AWS accounts, EKS/Helm/Argo CD setup, resolved drift from changes made outside code |
| AWS           | `{{< experience-years start="2025-07-01" >}}` | EKS, EC2, VPC, RDS, DMS \| Zero-downtime data-center-to-AWS move with DMS CDC, Spot/On-Demand node groups, IRSA |
| Argo CD       | `{{< experience-years start="2023-12-01" >}}` | GitOps deployments (auto sync in dev, manual sync in production), GitHub Actions self-hosted runners, Jenkins |
| Grafana       | `{{< experience-years start="2025-04-01" >}}` | Built monitoring with Prometheus, Loki, Tempo, and OpenTelemetry; availability SLI/SLO with error budget and burn rate dashboards |
| Linux         | `{{< experience-years start="2022-03-06" >}}` | **Certified - Linux Master Level-II**, **AWS CCP** \| Server operations |
| Java          | `{{< experience-years start="2023-03-06" >}}` | Settlement, back-office, and batch systems on a fintech platform |
| Kotlin        | `{{< experience-years start="2023-08-01" >}}` | Primary language for MSA/modular monolith services and an LLM agent |
| Spring Boot   | `{{< experience-years start="2023-03-06" >}}` | REST APIs, JWT authn/authz, OpenFeign, JUnit 5 & ArchUnit tests |
| Spring Batch  | `{{< experience-years start="2023-05-01" >}}` | Chunk/Partitioning migration, metadata deadlock fix |
| MySQL         | `{{< experience-years start="2023-03-06" >}}` | **Certified - SQL Developer** \| Query tuning, replication lag and collation issues, RDS MySQL 8.0 → 8.4 upgrade |

## **Work Experience**

### **Bootalk Inc.**
> AI-based real estate brokerage platform (210K+ members, 50K+ broker matches) <br>
>*2025.03 ~ Present ({{< work-duration start="2025-03-01" >}})* | DevOps · Back-end Engineer

{{< callout type="info" icon="code" >}}
**Tech Stack**: `AWS EKS` `GCP (GKE)` `Terraform` `Argo CD` `GitHub Actions` `Gateway API (Istio)` `Grafana` `OpenTelemetry` `Kotlin` `Spring Boot` `JPA` `MySQL` `Redis` `OpenAI Responses API`
{{< /callout >}}

- #### **Kubernetes Infrastructure and GitOps Deployment**
  Built a GitOps deployment environment on GKE with Argo CD and moved to EKS as our GCP credits ended; **rollback 12 → 2 minutes**, **deploy 15 → 5 minutes**
{{% details title="**See Details**" %}}
- **Period**: 2025.04 ~ 2026.04 | Solo · Proposed adoption, built and operated
- **[Problem]**
  - Our microservices ran with Docker Compose on one server, a single point of failure, and during deploys memory ran short and containers serving requests were often OOM-killed. Deploys ran via shell script (15 minutes); rollbacks meant SSH-ing in and restarting with a script (12 minutes)
- **[Key Contributions]**
  - Set up a separate development environment for a service that only had production. [**Adopted managed Kubernetes (GKE)**]({{< relref "/blog/infrastructure/docker-compose-to-k8s" >}}), verified it on the dev cluster, then applied it to production
  - Moved deployments to Argo CD GitOps with auto sync in dev and manual sync in production; CI runs on GitHub Actions self-hosted runners
  - On the dev cluster, traced partner API timeouts to the partner's firewall allowlist and fixed them with a static Cloud NAT IP for egress
  - [**JVM warm-up**]({{< relref "/blog/backend/performance/k8s-jvm-warm-up" >}}) reduced first-request latency after a deploy; a startupProbe keeps the pod out of rotation until warm-up ends
  - On the [**Terraform-built EKS cluster**]({{< relref "/blog/infrastructure/gke-to-eks-migration-after-startup-credits" >}}), stateless workloads run on Spot and volume-backed ones on On-Demand node groups, with IRSA for controller IAM
- **[Results]**
  - **Rollback 12 → 2 minutes**, **deploy 15 → 5 minutes**, **first request after a deploy 1.2–1.4 s → about 0.2 s**
  - Services spread across multiple nodes; containers that die are restarted automatically, so no more manual restarts
  - Moved from GKE to EKS **without service interruption**; after adding Spot node groups, monthly cluster-related cost fell below half of what it was on GKE
- **Tech**: `GKE`, `AWS EKS`, `Argo CD`, `GitHub Actions`, `Terraform`, `Helm`, `Docker`
{{% /details %}}

- #### **EKS and MySQL Upgrades, Migration to the Gateway API**
  Upgraded EKS (1.33 → 1.37) and MySQL (8.0 → 8.4) in production step by step and moved Ingress to the Gateway API
{{% details title="**See Details**" %}}
- **Period**: 2026.09 ~ 2026.11 | Solo · From planning to production rollout
- **[Problem]**
  - Extended support charges for EKS 1.33 and MySQL 8.0, plus the end of ingress-nginx support, meant upgrades and a replacement were needed, but we couldn't tell whether requests dropped during node rolls
- **[Key Contributions]**
  - [**Upgraded EKS in place rather than blue-green, one version at a time from 1.33 to 1.37**]({{< relref "/blog/infrastructure/eks-mysql-end-of-standard-support-upgrade" >}}); upgraded MySQL from 8.0 to 8.4 after measuring downtime on the dev DB
  - Ran the Ingress controller and user-facing services with 2 pods each, node-level anti-affinity, and PDBs so another pod takes requests when a node is drained
  - Rolled the dev node group first while measuring failures of external requests, found the causes (such as delayed endpoint updates), and fixed them with grace periods and preStop hooks
  - Compared controller replacements (Traefik, ALB) and chose the [**Gateway API (Istio)**]({{< relref "/blog/infrastructure/eks-node-upgrade-to-1-37-gateway-api" >}}); verified it with Python scripts that convert Ingress rules and compare responses, and with production access logs, before switching
  - Gave the Gateway pod readiness gates tied to NLB health checks and a longer Envoy drain time
- **[Results]**
  - No failed requests on the Gateway path during the EKS 1.37 production node roll
  - Upgraded the EKS control plane to 1.35 and MySQL to 8.4 first, stopping extended support charges from early September
  - Completed the per-host switch to the Gateway API and removed the ingress-nginx controller and the NLB in front of it
- **Tech**: `AWS EKS`, `RDS MySQL`, `Gateway API (Istio)`, `Envoy`, `NLB`, `Python`
{{% /details %}}

- #### **Codifying AWS Infrastructure (Introducing Terraform)**
  Brought AWS infrastructure that was mostly managed in the console into Terraform; **moved a data-center server to AWS without downtime**
{{% details title="**See Details**" %}}
- **Period**: 2025.07 ~ Present | Solo · Introduction and operation
- **[Problem]**
  - A separate data-center server that hosted both the app and its DB went down intermittently due to a hardware contact fault
  - Most production infrastructure was managed in the console and the docs were out of date, so the setup was hard to understand and unused resources lingered
- **[Key Contributions]**
  - [**When moving the data-center server to AWS**]({{< relref "/blog/infrastructure/from-on-premises-to-cloud-a-zero-downtime-migration-story" >}}), introduced Terraform for the first time to set up EC2, RDS, and VPC, and synced the DB with AWS DMS CDC
  - Imported [**existing resources in 2 AWS accounts**]({{< relref "/blog/infrastructure/gke-to-eks-migration-after-startup-credits" >}}) (RDS, security groups, ECR, GuardDuty, etc.) until plan showed no diff
  - State lives in a versioned, KMS-encrypted S3 remote backend with DynamoDB locking; production DBs and imported resources have prevent_destroy
  - Narrowed the GKE-allowed ports on an imported RDS security group from the full range to 3306, and cleaned up an unused Kinesis stream and an old search-server EC2 instance
- **[Results]**
  - **Moved the data-center server to AWS without downtime**; production resources in 2 AWS accounts and the EKS/Helm/Argo CD setup are managed as code, with drift from changes made outside code resolved
- **Tech**: `Terraform`, `AWS EC2/RDS/VPC`, `AWS DMS`, `S3`, `DynamoDB`, `KMS`
{{% /details %}}

- #### **Building the Monitoring System**
  Alerts now catch outages we used to hear about only from customers, **cutting mean time to detect (MTTD) from 41 minutes to 2**
{{% details title="**See Details**" %}}
- **Period**: 2025.04 ~ Present | Solo · Proposed, built, and operated
- **[Problem]**
  - Outages were only noticed through customer complaints
  - Later, ERROR log alerts also fired on failures that had already recovered through retries
- **[Key Contributions]**
  - Proposed adopting monitoring, compared ELK and Datadog, and built the [**Grafana stack (Loki, Tempo, Prometheus)**]({{< relref "/blog/infrastructure/building-a-monitoring-system" >}}); logs, metrics, and traces are collected with the OpenTelemetry Java Agent and a Collector sidecar
  - Alerts on service down, ERROR logs, latency, and resource usage go to our messenger with links to the log view
  - Defined a user-facing availability SLI (share of non-5xx responses) and an SLO (99.9%)
  - Switched HTTP request metrics, which captured only one pod's values through Ingress scraping, to per-pod OTLP push, and built [**error budget and burn rate dashboards**]({{< relref "/blog/infrastructure/from-observability-to-reliability-slo-error-budget" >}})
  - Set up an in-cluster local LLM that finds where errors originate without sending production logs to an external AI service (GPU nodes run only when needed via Karpenter), with remediation running only after approval
- **[Results]**
  - **MTTD 41 → 2 minutes**, **MTTR 2 h 32 min → 28 minutes** (including automatic recoveries)
  - Error budget tracked against the availability SLO (99.9%)
- **Tech**: `Grafana`, `Prometheus`, `Loki`, `Tempo`, `OpenTelemetry`, `vLLM`, `OpenCode`, `Karpenter`
{{% /details %}}

- #### **MSA Migration and Re-consolidation into a Modular Monolith**
  Core domains moved to MSA **with zero downtime**; the modular monolith re-consolidation cut **pods from 26+ to 5–7** and **cluster costs by 36%**
{{% details title="**See Details**" %}}
- **Period**: 2025.04 ~ 2026.02 | Team of 4 · Designed and built 5 of 13 services (settlement, listings, matching, etc.); proposed, designed, and built the modular monolith re-consolidation
- **[Problem]**
  - Matching logic (connecting brokers with buyers and sellers) joined the listings table directly, so tightly coupled that domains couldn't be split off one at a time
  - After the migration, managing deployment pipelines and tracing incidents across 13 services (26+ pods) was a burden, and cluster costs were high
- **[Key Contributions]**
  - Proposed a [**partial big bang**]({{< relref "/blog/architecture/is-gradual-msa-transition-an-illusion" >}}) that moved the domains a gradual migration couldn't separate (listings, matching, brokers) together, implemented with hexagonal architecture
  - During the transition, used dual writes to both DBs with a verification batch for mismatches, keeping an immediate rollback path to the legacy system
  - Before release, found that a procedure slowed to 457 ms in the dev environment (56–70 ms in production) because of a [**collation mismatch**]({{< relref "/blog/backend/troubleshooting/mysql-collation-performace" >}}); brought it to 42 ms and unified collation across 121 tables
  - After merging per-service repos into a [**multi-module monorepo**]({{< relref "/blog/architecture/msa-to-multi-module" >}}), proposed, designed, and built the [**modular monolith re-consolidation**]({{< relref "/blog/architecture/msa-to-modular-monolith" >}}), replacing OpenFeign calls with module interface calls and distributed transactions with local transactions inside modules
  - Merged the deployment manifests of all services except notifications and batch into one app, and switched to it by changing only Ingress routing, with no client impact
  - Found ~120 `@Transactional` usages without a transaction manager silently bound to `@Primary`; assigned managers across 8 modules and added ArchUnit tests to prevent regressions
- **[Results]**
  - Core domains moved to MSA **with zero downtime**. The modular monolith re-consolidation cut **deployable units from 13 to 3**, **pods from 26+ to 5–7**, and **cluster costs by 36%**
  - [**Full test run 45 → 10 minutes**]({{< relref "/blog/backend/performance/ci-test-build-optimization" >}}) (JUnit 5 thread parallelism, etc.)
- **Tech**: `Kotlin`, `Spring Boot`, `JPA`, `OpenFeign`, `AWS SNS/SQS`, `MySQL`, `JUnit 5`, `ArchUnit`
{{% /details %}}

- #### **[Bootalk AI](https://bootalk.co.kr/ai/chat): LLM-based Conversational Real Estate Agent**
  Built the agent loop and **shipped on web and app in 2026.11**; **LLM calls per question 2.9 → 2.3**
{{% details title="**See Details**" %}}
- **Period**: 2025.08 ~ Present | Team of 2 · Designed and built the agent pipeline
- **[Problem]**
  - The [**Plan-and-Execute listing recommender**]({{< relref "/blog/architecture/ai-property-recommendation-system" >}}) I had designed and operated answered once and stopped, so it couldn't handle follow-up questions or re-searches and didn't lead to broker requests
- **[Key Contributions]**
  - Implemented the [**agent loop**]({{< relref "/blog/architecture/real-estate-integrated-agent" >}}) in plain Kotlin without Spring AI or LangChain4j (Spring AI would have required a major Spring Boot upgrade), connecting 30 tools
  - Logged LLM and tool calls with tokens and latency to trace the basis of each answer, and verified prompt and tool changes before and after with regression scripts and a set of real user questions
  - Let search tools take the values they need directly, removing one tool-call step, and added a real-estate Q&A RAG tool on Elasticsearch vector search
  - Actions with real effects, such as broker requests and alert sign-ups, are only proposed by the LLM and [**run after the user approves**]({{< relref "/blog/architecture/real-estate-integrated-agent-llm-boundary" >}}) (human-in-the-loop); iterations and tokens are capped
  - Concurrent requests in the same conversation are blocked with a Redis distributed lock, with optimistic locking (`@Version`) as a second check if the lock is released by a failure or TTL expiry; per-user rate limiting
- **[Results]**
  - **Shipped in 2026.11**: search, price lookups, and brokerage fee calculation through broker requests and alert sign-ups now happen in one conversation. On a user's first question in production, **LLM calls per question 2.9 → 2.3**
  - **89% prompt-cache hit rate on production input tokens** (fixed order of system prompt and tool definitions)
- **Tech**: `Kotlin`, `Spring Boot`, `OpenAI Responses API (Tool Calling)`, `Elasticsearch`, `MySQL`, `Redis`
{{% /details %}}

- #### **API, Query, and Batch Performance**
  Apartment complex info API **P95 4,045 ms → 50 ms or less**, trading volume ranking API **P95 1,900–2,400 ms → 95 ms**
{{% details title="**See Details**" %}}
- **Period**: 2025.12 ~ 2026.11 | Team of 2 · Root-cause analysis and implementation
- **[Problem]**
  - Some APIs took seconds at P95, and a user alert batch was slow
- **[Key Contributions]**
  - [**Identified the cause first with traces and EXPLAIN**]({{< relref "/blog/backend/performance/backend-api-performance-optimization" >}})
  - Applied Cache-Aside (with DB fallback when Redis fails) to the apartment complex info API, which joined 6 tables on every request
  - Replaced an uncacheable coordinate-based map query with a [**tile API**]({{< relref "/blog/backend/performance/making-map-queries-cacheable-with-tiles" >}}) and fixed when the web client fetches
  - Rewrote non-sargable conditions in the trading volume ranking API
  - Fixed N+1 queries in the user alert batch with bulk lookups
- **[Results]**
  - Apartment complex info API **P95 4,045 ms → 50 ms or less**
  - **Markers shown after a map drag 739–1,063 ms → 9–124 ms** (measured on the production web)
  - Trading volume ranking API **P95 1,900–2,400 ms → 95 ms**
  - User alert batch (together with a colleague's query improvement): **average 50 → 21 minutes**, **max 87 → 25 minutes**
- **Tech**: `Kotlin`, `Spring Boot`, `JPA`, `QueryDSL`, `MySQL`, `Redis`, `Spring Batch`, `Grafana`, `Tempo`
{{% /details %}}

- #### **Authentication, Authorization, and Payments**
  JWT authn/authz across all APIs, refresh token rotation, Toss Payments and iOS in-app purchase integration
{{% details title="**See Details**" %}}
- **Period**: 2026.01 ~ Present | Team of 2 · Design and implementation
- **[Problem]**
  - With refresh token rotation, simultaneous reissue requests could be judged as token theft
  - Paid features needed verification to stop one payment from being used more than once
- **[Key Contributions]**
  - Applied JWT authn/authz to all APIs (annotation-based RBAC, authentication required when there is no annotation); user identifiers come only from the token, blocking tampered request values
  - Fixed the race condition in simultaneous refresh token reissue with a pessimistic lock and a grace period; on reuse detection, the whole token family is revoked
  - Built OAuth 2.0 social account linking and unlinking
  - Integrated Toss Payments and iOS in-app purchases (App Store Server API, JWS signature verification); at approval, the payment is matched against the items stored on the order, and re-approval is idempotent
- **[Results]**
  - Resolved the race condition in simultaneous reissue and blocked reuse of a single payment
- **Tech**: `Kotlin`, `Spring Boot`, `JWT`, `MySQL`, `Redis`, `Toss Payments`, `App Store Server API`
{{% /details %}}

---

### **HelloFintech Co., Ltd.**
> P2P online investment-linked finance platform (KRW 2.5 trillion cumulative loans) <br>
>*2023.03 ~ 2025.03 (2 years)* | Back-end Developer

{{< callout type="info" icon="code" >}}
**Tech Stack**: `Java` `Spring Boot` `Spring Batch` `JPA` `QueryDSL` `MyBatis` `MySQL` `Redis (Redisson)` `Kubernetes (NHN Cloud NKS)` `Jenkins` `Argo CD`
{{< /callout >}}

- #### **Infrastructure Operations in a Network-Segregated Financial Environment**
  **Ran Kubernetes and Jenkins/Argo CD deployments alone for 7 months** in a network-segregated environment
{{% details title="**See Details**" %}}
- **Period**: 2023.12 ~ 2024.07 | Solo · Operations owner
- **[Problem]**
  - A latest-tagged APM agent init-container image could no longer be pulled, and every deploy failed
  - `@Async` jobs disappeared after HPA scale-in, and sessions were lost on pod replacement
- **[Key Contributions]**
  - Volunteered to take over infrastructure and, after a one-month handover, ran Kubernetes (NHN Cloud NKS) and Jenkins/Argo CD deployments alone in a network-segregated environment
  - Handled deployments for all services and ran FortiGate firewall policies, VPN and OfficeKeeper accounts, and the DBSAFER access approval process
  - Removed the APM init container to unblock releases, then pinned image versions
  - Narrowed down the lost `@Async` jobs using pod shutdown logs and confirmed that Tomcat's graceful shutdown waits only for in-flight requests
  - Made the `@Async` thread pool drain its remaining work after the shutdown signal ([**graceful shutdown**]({{< relref "/blog/backend/troubleshooting/graceful-shutdown-async" >}})), and moved sessions, which were lost on pod replacement, to Redis
- **[Results]**
  - Restored deployments for all services; no more loss of `@Async` jobs or sessions during HPA scale-in and pod replacement
- **Tech**: `Kubernetes (NHN Cloud NKS)`, `Jenkins`, `Argo CD`, `FortiGate`, `Redis`
{{% /details %}}

- #### **Settlement Renewal**
  Consolidated settlement logic into one settlement server, cutting **average ticket lead time from 4 weeks to 2**
{{% details title="**See Details**" %}}
- **Period**: 2024.06 ~ 2025.03 | Team of 4 · Proposed and led design and build
- **[Problem]**
  - Settlement logic, which pays principal and interest out to investors, was spread across 3 servers, 13 stored procedures, and 11 functions, so changes touched many places, and concurrent calls corrupted some settlement data
- **[Key Contributions]**
  - Proposed consolidating into a single settlement server and, once adopted, designed a gradual migration
  - Each time a piece of logic moved, checked the new server's results against the legacy procedures; prevented duplicate debits and payouts with a Redisson distributed lock
  - Introduced PR-based code review and [**Git Flow**]({{< relref "/blog/culture/git-flow-introduction" >}}) to a team that had been merging straight into the dev branch, with priority labels (P1–P5) on review comments
- **[Results]**
  - **Average ticket lead time 4 → 2 weeks** (to ticket completion)
  - No mismatches against the legacy stored-procedure results; the data corruption from concurrent calls did not recur after the settlement servers were consolidated
- **Tech**: `Java`, `Spring Boot`, `JPA`, `MySQL`, `Redisson`
{{% /details %}}

- #### **Back-office Incident Resolution and Performance**
  Resolved connection exhaustion; housing price API **average response 5.1 s → 1.3 s**
{{% details title="**See Details**" %}}
- **Period**: 2023.04 ~ 2025.03 | Team of 4 · Root-cause analysis and implementation
- **[Problem]**
  - The production back office had a connection exhaustion outage, read-after-write inconsistencies, and an external housing price API averaging 5.1 seconds
- **[Key Contributions]**
  - Reproduced the [**HikariCP deadlock**]({{< relref "/blog/backend/troubleshooting/hikaricp-deadlock-with-jpa-mybatis" >}}), where each request held two connections and drained the pool, by setting the pool to 1 connection; traced it to OSIV plus mixed JPA and MyBatis access and removed the mixed access
  - Fixed read-after-write inconsistencies caused by [**replication lag**]({{< relref "/blog/backend/troubleshooting/db-replication-lag" >}}) with an AOP that reads from the master (read-your-writes)
  - Applied [**Cache-Aside**]({{< relref "/blog/backend/performance/look-aside-cache-api-perf" >}}) to the external housing price API, except for loan-limit checks, which still read the source
- **[Results]**
  - **76% fewer housing price API calls**, **average response 5.1 s → 1.3 s**
- **Tech**: `Java`, `Spring Boot`, `JPA`, `QueryDSL`, `MyBatis`, `Redis`, `MySQL`
{{% /details %}}

- #### **Chunk/Partitioning Migration of the Deposit Balance Verification Batch**
  **Longest transaction 22 minutes → about 0.01 seconds**, **average run time 13.3 → 4.8 minutes**
{{% details title="**See Details**" %}}
- **Period**: 2023.05 ~ 2024.12 | Team of 3 · Root cause, proposed the migration, technical decisions and code review
- **[Problem]**
  - The existing batch that checks investors' deposit balances against bank balances kept raising false mismatch alerts, because a transaction running up to 22 minutes pinned its MVCC snapshot
- **[Key Contributions]**
  - Identified the pinned MVCC snapshot as the cause of the false alerts, proposed a [**Chunk/Partitioning migration**]({{< relref "/blog/backend/performance/spring-batch-tasklet-to-chunk" >}}), and migrated with 2 teammates
  - Resolved a [**metadata deadlock**]({{< relref "/blog/backend/troubleshooting/spring-batch-job-deadlock" >}}) in the ongoing PHP/Crontab-to-Spring Batch migration by changing the JobRepository isolation level (moved some batches)
- **[Results]**
  - Deposits arriving mid-run are reflected almost in real time (**longest transaction 22 minutes → about 0.01 seconds**)
  - **Average run time 13.3 → 4.8 minutes**
- **Tech**: `Java`, `Spring Boot`, `Spring Batch`, `JPA`, `MySQL`
{{% /details %}}

## **Side Project**

#### **Upvy** - Educational Short-form Video Platform
> *2025.10 ~ Present* | [App Store](https://apps.apple.com/app/upvy/id6756291696) | [Play Store](https://play.google.com/store/apps/details?id=com.upvy.app) | [GitHub](https://github.com/12OneTwo12/upvy)

- **Overview**: Educational short-form platform that turns scroll time into learning time
- **Tech**: `Kotlin` `Spring WebFlux` `R2DBC` `React Native` `Vertex AI`
- **Highlights**: Solo development · Live on App Store · 79% test coverage
- **Key Implementation**: AI-powered YouTube video auto-editing pipeline (Vertex AI Gemini + Speech-to-Text)

## **Education**

- **Korea National Open University**, Computer Science (transfer student, enrolled) (2025.03 ~ Present)
- **Academic Credit Bank System**, Computer Engineering credits completed (2022.11 ~ 2024.10)
- **Korean International School Ho Chi Minh City**, graduated (2014.03 ~ 2017.02)

## **Certificate**

- **[ISTQB CTFL]({{< relref "/blog/reflection/istqb-ctfl" >}})** \| ISTQB / 2026.04
- **[Certified Kubernetes Administrator (CKA)](https://www.credly.com/badges/e357623d-2e5c-4c5c-aed9-d3e90f06aa56/public_url)** \| CNCF / 2025.11
- **Linux Master Level 2** \| KAIT / 2024.10
- **[Certified Cloud Practitioner (CCP)](https://www.credly.com/badges/924d4107-fbcb-4a48-abed-7f42266ae34f/public_url)** \| AWS / 2024.08
- **SQLD** \| Korea Data Agency / 2022.12

## **Activity**

- **Open Source**: Spring Security Javadoc improvement [PR#16216](https://github.com/spring-projects/spring-security/pull/16216) (2024.12)
- **Tech Study**: [Backend Article Study](https://minnim1010.notion.site/6af63324e8614108bf32b0c2f5a1c87c) (2023.08 ~ 2026.10)
- **Training**: [Big Data Based Intelligent SW and MLOps Developer Course](https://inthiswork.com/archives/105995) (2022.07 ~ 2022.12)
