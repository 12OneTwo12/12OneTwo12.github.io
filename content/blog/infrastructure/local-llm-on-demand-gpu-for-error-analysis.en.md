---
title: "Letting AI Analyze Production Errors Without Sending Logs Outside: A Local LLM and Human-Approved Actions"
tags:
  - "llm"
  - "aiops"
  - "vllm"
  - "opencode"
  - "karpenter"
  - "eks"
  - "gpu"
  - "security"
date: '2026-12-21'
images:
  - "https://www.dropbox.com/scl/fi/j5anrvqsjiea6r533l6eo/local-llm-cover-result-approval.png?rlkey=eid2yd27efhkrufmb5xsucxcb&raw=1"
draft: false
description: "How we rebuilt the production error analysis we had handed to an external AI service so that raw production logs never leave our cluster. We attached a model running inside the cluster to OpenCode so it could look through the code itself, gave the model read-only access only, and made any action that changes production run only after a person approves it."
---

![A production alarm thread with the local LLM's analysis posted as replies, the GitHub issue the model wrote, and an action proposal with approve and reject buttons](https://www.dropbox.com/scl/fi/j5anrvqsjiea6r533l6eo/local-llm-cover-result-approval.png?rlkey=eid2yd27efhkrufmb5xsucxcb&raw=1)

Hello.

I'm Jeong Jeong-il, a backend developer working at a PropTech platform.

Today I'd like to share how we rebuilt the flow in which, whenever a production error occurs, AI reads the logs and code and writes down candidate causes, **this time without sending raw production logs outside our company's cluster**.

Our team is small, so we had been handing error analysis to AI, but that meant sending logs to an external AI service, and personal-data masking alone could not hide everything.

Along the way, we **attached a model we run inside the cluster ourselves (a local LLM) to OpenCode so it could look through the code on its own, gave the model read-only access only, and set things up so that any action that changes production runs only after a person approves it**.

I'll cover what we were trying to protect, what we accepted in exchange, and how we made up for the weaknesses of a model we run ourselves.

## How We Came to Hand Error Analysis to AI

Our team is small. When an ERROR log alert came in, a few people had to take turns reading the logs, following traces, and finding the cause in the code. Since early this year, we had been trying to hand this repetitive work to AI.

At first, we [automated error-alert handling with OpenClaw]({{< relref "/blog/trends/openclaw-error-autopilot" >}}). When an error was detected through messenger alerts or periodic polling, an agent queried Loki and Tempo, analyzed the cause, and went as far as opening issues and PRs.

We had connected both the Claude API and a subscription account to OpenClaw. In April, Anthropic [changed subscription usage from third-party tools like OpenClaw to be billed as separate extra usage](https://www.infoworld.com/article/4154435/anthropic-cuts-openclaw-access-from-claude-subscriptions-offers-credits-to-ease-transition.html), so we paused this automation for a while. In November we rebuilt the same routine on top of Claude Code.

```mermaid
flowchart LR
    A["Script<br/>query logs · group · dedupe"] --> B["Claude Code<br/>root-cause analysis · local commit"]
    B --> C["Script<br/>verify · rerun tests"]
    C --> D["GitHub issue · PR"]
```

When we rebuilt it, we started by reducing the permissions given to the AI. Scripts query the logs, group errors with the same cause, and filter out errors that already have an open issue; the AI is called only when there is a new group of errors. We were also running a performance routine the same way every early morning, collecting slow queries to find where the bottlenecks were. We kept no GitHub token in the environment where the AI ran, and the issues and PRs the AI wrote to files were verified by scripts, which also reran the tests and only posted what passed.

We also applied regex masking to the logs we handed over. It hides emails, phone numbers, values shaped like resident registration or card numbers, and secrets like tokens, and for slow queries we only pass the query shape with values already stripped by MySQL.

```text
Before: Duplicate entry for user hong@example.com, phone 010-1234-5678
After:  Duplicate entry for user <email>, phone <phone>
```

## What We Wanted to Protect

A problem remained even after adding masking. Our masking is regex-based, so it can only hide values with a fixed format. Exception messages contain whatever strings developers put in them, and if values without a fixed format, like a name or an address, got mixed in, regex could not filter them out.

```text
Something like this: Failed to create contract for member Hong Gil-dong (Gangnam-gu, Seoul ...)  →  unchanged after masking
```

And once the AI started querying the production DB to find a cause, it was hard to promise that regex would hide everything in those results too.

Adding rules one at a time whenever we found a value we had missed did not look like it would ever end. We also considered putting a small model in front to hide values without a fixed format and leaving the analysis to Claude, but even with a model doing the hiding, the problem of missed values going outside remained. So instead, we set rules for how we use AI itself.

| Rule | How we keep it |
|---|---|
| Raw production logs and query results never leave the cluster | Run the model that reads the logs inside the cluster ourselves, and send out only the results a person needs to follow up |
| The model only reads | Give the model only repository reads and query tools scoped by read-only accounts; never pass it connection info or tokens |
| The model never changes production | Actions are proposed from a fixed list based on facts only, and run only after a person approves |

Here is what the structure looks like now. Raw logs and query results only move inside the dashed line, and the only things that go out are the results posted to issues and Slack. Actions that change production reach the executor only after a person approves them.

![Inside the production cluster are production data, the query tool, the investigation job, OpenCode and vLLM, the receiver, and the action executor; only results go out to GitHub issues and Slack, and actions run only after a person approves](https://www.dropbox.com/scl/fi/x5xfrpzjvjrtyhc7o2adl/local-llm-boundary-diagram-v2.png?rlkey=px3gt6d1et7bbikqobnue5bsk&raw=1)

However, running a model ourselves requires a GPU, and a model small enough for us to run is weaker than Claude. The sections below deal with these two things.

## Keeping the Raw Data Inside: A Self-Hosted Model Instead of Bedrock

We also considered calling the same Claude model through AWS Bedrock. Since the data is processed inside the company's AWS account and is not used for training, we saw it as safer than an external subscription. But the requests still go out to an AWS managed service outside our cluster, so it did not meet the rule above.

| | External subscription | Bedrock (Claude) | Self-hosted model |
|---|---|---|---|
| Where logs go | External service (after masking) | Inside the company AWS account, outside the cluster | Inside the cluster |
| Analysis quality | Baseline | Same model | To be measured |
| Cost | Flat rate | Per token | Per GPU hour |
| Operational burden | None | Almost none | Managing GPU nodes and the model |
| Moving to another cloud | No impact | Must switch the service we call | Serving stays the same; only node scaling changes |

We also wanted to avoid being tied to a particular cloud. This year we [moved from GKE to EKS as our GCP credits ran out]({{< relref "/blog/infrastructure/gke-to-eks-migration-after-startup-credits" >}}), and as a startup, we don't know when credit terms might make us move again. GCP also offers Claude through Vertex AI, but every move would mean redoing authentication and the way we call it.

vLLM, which we used for serving, is an open-source server with an OpenAI-compatible API, so it can run as a single Kubernetes Deployment. **We judged that we could take the serving side as-is and only change how nodes are scaled to fit whichever cloud we are on.**

## GPU Cost: Bringing It Up Only When Needed

### Why We Didn't Keep It Running

We had looked at a local model before and dropped the idea. The reason was the cost of keeping a GPU server running: an on-demand g5.xlarge in the Seoul region alone costs about $900 a month.

Looking into it, GPU model serving usually falls into two patterns depending on how it's used.

| Use case | Typical setup |
|---|---|
| Services where users wait for an answer (chatbots, etc.) | Keep at least one instance running and scale with load; users can't wait out a cold start |
| Asynchronous or batch work (bulk processing, periodic analysis, etc.) | Bring it up only when needed and scale to zero; an idle GPU is the biggest cost |

Our routine fell into the second. Even on the cheapest g6.xlarge spot, keeping it always on would cost about $340 a month, and the GPU would actually be working for only a small part of that month.

In fact, this work did not need the model to be up all the time. It is not a service where users wait for an answer; it leaves results when an error happens, so it doesn't matter if the analysis is a few minutes late. The model is also only called when there is a new error, so if we kept it on, the GPU would sit unused most of the time. Since the work is short, we decided that if a spot instance got reclaimed, we could simply run it again.

| Setup | Cost |
|---|---|
| g5.xlarge (24GB) on-demand, always on | About $900/month |
| g6.xlarge (24GB) spot, always on | About $340/month |
| g6e.xlarge (48GB) on-demand, always on | About $1,670/month |
| g6.xlarge (24GB) spot, only when analyzing | About $0.07 per run + analysis time |
| g6e.xlarge (48GB) spot, only when analyzing | About $0.2 per run + analysis time |

*One run is estimated from the cold start (about 4m20s for 24GB, about 5 minutes for 48GB) plus the 5-minute wait before the node is reclaimed, using hourly prices in the Seoul region on December 18, 2026 (g5.xlarge on-demand about $1.24, g6.xlarge spot about $0.47, g6e.xlarge spot about $1.17, g6e.xlarge on-demand about $2.29). Extra charges for disk throughput and IOPS, and snapshot storage, are not included. Why we came to need 48GB is covered in the comparison section later.*

**We decided to bring up a GPU node when there is something to analyze and return to zero nodes when it's done.** In exchange, we have to accept the time it takes to start from scratch every time, the cold start.

### How to Scale Nodes Up From Zero

Our existing node groups had fixed sizes, so we needed a separate way to take GPU nodes from zero to one and back to zero.

| | Cluster Autoscaler + managed node group | Karpenter | EKS Auto Mode |
|---|---|---|---|
| How it works | Increases or decreases the node count of a node group | Picks an instance that fits pending pods right away | AWS also operates node management for you |
| Instance types | Fixed in advance per node group | Chooses among candidates based on current price and capacity | Same as Karpenter |
| Impact on the existing cluster | Small | Small | Large |
| Extra cost | None | None | Extra charge per managed instance |

We adopted Karpenter for a single GPU NodePool only. What I weighed most was GPU spot capacity. GPU spot capacity differs by instance type and changes constantly, while a node group requires the type to be fixed in advance. **Since Karpenter looks at price and capacity at the moment a pod appears and picks an instance as long as we pass it candidates like g6, g5, and g6e, I thought it fit this situation better.** Now that we need a 48GB GPU, as explained later, we pin the GPU to L40S and let it choose the size, spot or on-demand, and the AZ within that. Auto Mode has AWS take over not only nodes but also networking and storage components, so I judged its scope too large to turn on for a single GPU node.

We also considered a few other approaches but didn't choose them, for the reasons below.

- **A script that toggles a managed node group between 0 and 1**: Set the node count to 1 before analysis and back to 0 after. But if the script dies midway, the GPU node is left running.
- **Launching EC2 spot instances directly outside the cluster**: It adds a server outside Kubernetes whose deployment and permissions have to be managed separately.
- **Fargate**: No node management, but it doesn't support GPUs.

We didn't touch the existing node groups, and the Karpenter controller runs on an existing node group that Karpenter does not manage. If it ran on nodes it launches and reclaims, it could end up reclaiming itself.

```mermaid
sequenceDiagram
    participant J as Investigation job (Job)
    participant K as Kubernetes
    participant KP as Karpenter
    participant N as GPU node
    participant V as vLLM

    J->>K: vLLM replicas 0 → 1
    K-->>KP: Pod Pending (GPU request)
    KP->>N: Launch a matching instance
    N-->>K: Node Ready, pod scheduled
    J->>V: Analysis request (in-cluster Service)
    J->>K: Done, replicas 1 → 0 (even on exceptions)
    Note over KP,N: If empty for 5 minutes
    KP->>N: Reclaim node
```

The investigation job that does the analysis scales the GPU up and down itself. It raises vLLM's replicas to 1 only when there is a new error, and lowers it back to 0 when the analysis is done, even if an exception occurs midway. So that the scheduled run and an alarm-triggered run don't overlap and scale the GPU down under each other, the investigation job takes a lock so only one runs at a time. The investigation job's service account only has permission to read the vLLM Deployment and change its replicas, and to read the state of production pods.

When a node has been empty for 5 minutes after the pod goes away, Karpenter reclaims it. This is slack so that when errors to analyze come in back to back, they are handled on the same node instead of launching a new one. We capped the NodePool at one GPU so that even if something goes wrong, multiple GPU nodes won't come up.

![Karpenter logs: after raising vLLM replicas to 1, a spot GPU node is ready in 50 seconds, and 5 minutes after lowering them to 0, the node is reclaimed](https://www.dropbox.com/scl/fi/um1ajmnu4ttdqzeqb94i2/local-llm-karpenter-node-lifecycle.png?rlkey=v4cjrxhvf9dyp4txl5n3nva2g&raw=1)

*Selected lines from the Karpenter controller logs when we raised vLLM replicas to 1 and then lowered them to 0.*

When we raised replicas to 1, Karpenter picked a spot g6e.xlarge and had the node ready in 50 seconds; when we lowered it to 0, Karpenter judged the node empty after 5 minutes and started reclaiming it. Once the instance terminates and the node is removed, we are back to zero GPU nodes.

### Spot First, On-Demand When Spot Isn't Available

When we looked up prices to use GPU spot, there was no g5 or g6 spot at all in the AZ where our existing nodes run, while in another AZ a g6.xlarge spot cost about $0.47 per hour (Seoul region, December 18, 2026).

GPU nodes don't exchange data directly with the DB, so there was little reason to keep them in the same AZ. We added an AZ where spot prices were listed to the subnets GPU nodes can launch in, and configured it to pick spot first and fall back to on-demand.

At first, the account's GPU spot quota was 0, so we couldn't get spot at all; Karpenter immediately fell back to on-demand, and within 60 seconds `nvidia-smi` checked out fine. After we raised the quota, nodes mostly came up as spot, and even on a day when we got a "no spot capacity" response, it switched to on-demand in a little over 10 seconds and the analysis carried on. For both spot and on-demand, nodes became Ready in under a minute.

![Karpenter logs: node creation fails due to insufficient spot capacity, and 11 seconds later an on-demand g6e.xlarge is launched instead](https://www.dropbox.com/scl/fi/0ye01jm55eqvgzdg26g5c/local-llm-karpenter-spot-fallback.png?rlkey=42536k5fljb9r6nml00n8sknq&raw=1)

*Selected lines from the Karpenter logs on a day when there was no spot capacity as the early-morning performance routine brought up the GPU.*

### Model and Serving

We picked the model against three conditions.

- The first GPU we'd use was in the 24GB class (L4, A10G), so the model had to fit on a single card once quantized to 4 bits.
- Since the node only comes up for a few minutes, it had to generate tokens quickly. Since fewer parameters computed per token means faster generation on the same GPU, we weighed this heavily.
- The work is reading code to find causes, so it had to be strong at code, and to use it as an agent later, it had to follow tool calls well.

With these conditions, we compared the candidates. For reference, a dense model computes all of its parameters for every token, while a Mixture-of-Experts (MoE) model only passes through some of its expert layers per token.

| Model | Architecture | 4-bit on 24GB | Verdict |
|---|---|---|---|
| Qwen2.5-Coder-32B | Dense 32B | Fits (about 19GB) | Strong at code, but computes all 32B per token, so slow on an L4 |
| Devstral Small | Dense 24B | Fits | Built for agentic coding, but also dense, computing 24B per token |
| gpt-oss-20b | MoE 21B, about 3.6B per token | Fits | Fast, but a general reasoning model rather than code-specialized |
| Small models like Qwen2.5-Coder-7B | Dense 7B | Plenty of room | Fast, but not enough for following multiple files to find a cause |
| **Qwen3-Coder-30B-A3B** | MoE 30B, about 3.3B per token | Fits (about 18GB) | Code-specialized and built with agents and tool calling in mind; 3B-class compute |

**So among code-specialized models that fit in 24GB, we chose Qwen3-Coder-30B-A3B, the one with the least compute per token.**

At first, we put a 4-bit (AWQ) quantized version on a single L4 with 24GB of GPU memory. Quantization stores weights at lower precision; at 4 bits the weights are about 18GB, which fits on the smallest GPU instance. In exchange, the KV cache left after loading the weights, the space that remembers tokens already read, was only a little over 22,000 tokens, so we limited a single request to 16,384 tokens. We later moved this setup to a 48GB GPU and an FP8 version when we switched to having the model read files itself during analysis.

We compared serving tools as well.

| Serving tool | Strengths | What didn't fit this work |
|---|---|---|
| Ollama, llama.cpp | Easy to install and convenient on a single machine | Built mostly around the GGUF format, so Qwen's AWQ and FP8 weights are hard to use as-is; closer to personal or single-server use |
| SGLang | A high-performance server similar to vLLM | Fewer Kubernetes deployment examples and references than vLLM |
| **vLLM** | Serves AWQ and FP8 weights as-is, OpenAI-compatible API, built-in parser for Qwen3's tool-call format, official Docker image | |

We chose vLLM because it could serve Qwen's AWQ and FP8 weights as-is and supported the tool calling we'd need when moving to an agent later.

We exposed vLLM only through an in-cluster Service. The first time we brought it up, vLLM exited in the final step of loading the weights and initializing the engine, with an error saying `VLLM_PORT` looked like a URI.

The cause was the Service name. Kubernetes automatically injects environment variables like `<NAME>_PORT` for each Service into pods in the same namespace, a feature kept for compatibility with old Docker links. Because we named the Service `vllm`, `VLLM_PORT=tcp://<ClusterIP>:8000` was injected. vLLM, however, reads environment variables starting with `VLLM_` as its own settings, and `VLLM_PORT` is the setting for a port number. We added `enableServiceLinks: false` to the pod spec so the pod doesn't receive these variables.

```yaml
spec:
  enableServiceLinks: false   # a Service named vllm injects VLLM_PORT
  containers:
    - name: vllm
      image: vllm/vllm-openai
      args:                             # current settings after moving to 48GB
        - --model=Qwen/Qwen3-Coder-30B-A3B-Instruct-FP8
        - --max-model-len=65536
        - --enable-auto-tool-choice     # let the model call tools
        - --tool-call-parser=qwen3_xml
```

### Reducing Cold Start

Because the setup starts from zero nodes, the cold start becomes the analysis delay. Before reducing it, we measured each stage from node launch until the first inference was possible. The measurements below are from when we were using a 24GB GPU and the 4-bit model.

![Cold start time by stage: default throughput, 600MB/s throughput, and after applying the snapshot](https://www.dropbox.com/scl/fi/ak7owtvmjvsetj7v2u0dt/local-llm-cold-start-before-after.png?rlkey=uuf9is9v5bu2hqehoocs2utqu&raw=1)

*Time by stage from an empty state until the first inference was possible. The top bar is a run that failed at the end of engine initialization, so its total is approximate.*

In the first measurement, the longest stage was pulling the image (5m10s), and downloading the weights and loading them onto the GPU each took around 2m30s. What stood out was the speed of the two weight stages: they do different things, but both ran at about 125MB per second. Both go through the same node disk, and 125MB/s is the default throughput of a gp3 volume. The image is also unpacked onto the same disk, so we treated the disk as the common bottleneck and raised the volume's throughput to 600MB/s and its IOPS to 6000. **As a result, pulling the image dropped to 1m48s, each weight stage dropped under a minute, and the total went from about 13 minutes to 6m16s.**

Even so, the longest remaining stage was still pulling the image. If we pull the same image every time, I thought it would be better to have it pulled ahead of time, so we made a snapshot of a data volume with the image already pulled and had GPU nodes launch from that snapshot. **With image pulling down to zero, the cold start dropped to 4m20s.**

After switching to the 48GB GPU and the FP8 model, it took about 5 minutes from an empty state until ready. The weights had grown to 31GB, and vLLM downloaded them fresh from Hugging Face every time it started.

After a day of repeated testing with this setup, we got an AWS cost anomaly detection alert. That day's cost was twice the usual, and most of the increase was NAT gateway processing charges. GPU nodes sit in a private subnet, so every 31GB download went through NAT. The NAT charge alone was about $1.8 per startup, more than the GPU charge for one run.

![Daily NAT gateway processing charges: under $1 normally, jumping to $36.4 on the testing day, and back under $1 after the weight snapshot](https://www.dropbox.com/scl/fi/p0trbag7downelb3njz7f/local-llm-nat-cost-daily.png?rlkey=egvpv3820bqfqjd5nrmpxhuce&raw=1)

*Daily NAT gateway processing charges from Cost Explorer. The $2.6 on the next day is from downloading the weights once to build the snapshot.*

Since we were already putting the image in a snapshot, we put a pinned version of the weights in the snapshot the same way, and changed vLLM to read the weights on the node and not download anything from outside (`HF_HUB_OFFLINE=1`). **After that, no data went through NAT at startup.**

Startup time, however, did not drop as much as we expected. Right after the change, the weights were read at about 300MB per second and startup took 294 seconds, about the same as before, but later the early-morning routine took more than 15 minutes on some days with the same setup. When we brought it up again and looked at each stage, it took almost 4 minutes just from the container starting until vLLM printed its first log, and the weights still hadn't finished loading after 10 minutes. During that time, the data volume was actually read at a few MB to a little over 10MB per second, unlike the 600MB/s throughput we had configured.

![Actual read speed of the data volume created from the snapshot, staying at 1–16MB/s per-minute averages](https://www.dropbox.com/scl/fi/pvmr2whjt9be7rhs0mscw/local-llm-ebs-first-read.png?rlkey=p5a85f9z1ilu7rp00sddx5u4b&raw=1)

*Volume read bytes from CloudWatch converted to per-minute average speed.*

A volume created from a snapshot fetches each block from S3 the first time it is read. By putting both the image and the weights in the snapshot, the download time moved to the first-read time, and that speed varied a lot from day to day. **We eliminated the NAT cost, but startup time now depends on how fast the snapshot is first read.**

## Model Quality: Comparing With Claude on the Same Errors

We decided to compare on the same errors before deciding whether we could switch to a local model.

- **Cases**: production bugs that the Claude Code routine had analyzed and filed as issues.
- **Local model input**: the error logs and environment from those issues, plus the code at the commit deployed to production.
- **Reference answer**: the root-cause analysis Claude Code wrote on the same issue. We compared whether the local model's answer matched the reference on cause location, cause, and fix direction, and graded it as correct, partial (only partly correct), or wrong.

The conditions were not the same. Claude Code was an agent that analyzed by querying the repository, DB, and traces directly, while the local model started out receiving material the routine had picked and answering once.

### Round 1: A Single Call

Calling vLLM directly is one request and one response, so the model could not open other files along the way. In the single-call setup, a script therefore cut out the code around the line the stack trace pointed to, and for logs without a stack trace, it searched the code for the fixed text of the message and passed in the surrounding code.

It got the cause location right in roughly eight out of ten cases, and mostly got errors right where the stack trace was clear and the cause was on that line, like NPEs, column length overflows, and enum conversion failures. Each response also took only 2–6 seconds.

The wrong answers had things in common.

- Logs without a stack trace didn't get a single correct grade. The text search often pointed to the wrong file, and the model made up a cause from that code. On these errors, Claude Code searched the repository itself to find candidate locations.
- It classified almost every error as a code defect, including ones the reference answer saw as data problems or external service outages.
- It proposed fixes that removed defensive code, such as telling us to "return the first value" for a check that throws an exception on purpose.
- It filled in facts that weren't in the input, such as using a different exception name than the real one or describing an input value backwards.
- Its checks were shallow. Claude Code checked column lengths in the schema, looked for other call sites with the same pattern, and even checked whether the issue had already been fixed on the latest branch. A single call can't do checks like these.

The third pattern shows clearly in the case below. Both answers pointed to the same line as the cause location, but they read that line differently.

![For the same error, Claude Code saw intended defensive code and judged it a data problem, while the local model saw a code defect and proposed returning the first ID](https://www.dropbox.com/scl/fi/lcdn3a7pp15wwb526h4w8/local-llm-claude-vs-local.png?rlkey=wqq6qzcpbv3ylf2965pzzivg9&raw=1)

*Only the relevant parts of the two answers to the same error. Class names have been changed.*

**I judged that the first and last patterns came from a structure in which the model could not look things up on its own.** Root-cause analysis means deciding what to look at next after reading code, so we decided to switch to an agent approach where the model opens files itself, and measure again.

### Choosing a Harness

For a model to read files using tools, it needs a program that runs that loop for it, a harness. These were the candidates.

| Approach | Pros | Cons |
|---|---|---|
| Fixed multi-step flow (the model only picks files to look at) | Predictable flow and cost | Misses errors that don't resolve in two or three steps |
| General-purpose harness (OpenCode) | No code to write, per-tool permission settings, easy to swap models | Long default prompt requires a bigger GPU; can't enforce it when the model ignores instructions |
| A small loop we build ourselves | Tools, permissions, and stop conditions enforced in code; short prompt | We have to build and maintain it |

We also considered other coding agents. Attaching a local model to Claude Code, which we were already using, wasn't an officially supported setup, and Qwen Code was tailored to Qwen models, so swapping models later looked difficult.

OpenCode was the fastest way to check whether "letting it look things up on its own narrows the gap with Claude." OpenCode is an open-source coding agent that works with any model behind an OpenAI-compatible API, so we connected it to vLLM as-is. At first we only enabled the tools for reading the repository; permission settings are covered separately later.

### Rounds 2 and 3: Results After Switching to an Agent

When we switched to an agent, we also changed the GPU and the model. The harness's default prompt and tool descriptions alone make the input long, and every file the model reads piles onto the input. In practice, a single case's input sometimes exceeded 40,000 tokens, so the 16,384 tokens on the 24GB GPU were not enough. We switched to a 48GB L40S (g6e) and to the FP8 version published by Qwen itself, raising the request length to 65,536 tokens. At the original precision (BF16), the weights alone are about 60GB and don't fit even on a 48GB GPU. FP8, on the other hand, is about 31GB, so we could raise the precision above 4 bits and still leave room for long inputs.

![Grade breakdown by round: single call, agent, agent + provided paths and instructions](https://www.dropbox.com/scl/fi/1f1uo2cy68ddkicjvjksm/local-llm-quality-by-round.png?rlkey=i30cgvyo3yey6deujb1j1maue&raw=1)

*Results of running the same errors through the three approaches. The reference answer is the root-cause analysis written by Claude Code, and the right side shows the share of correct cause locations.*

Even after switching to an agent and raising the model's precision, the results did not improve. The model often tried to read files by guessing their paths and failed, and in some cases it answered with generalities without reading a single file. Some errors it had gotten right with a single call actually got worse because of this.

We had scripts take over the parts where the model didn't need to wander. A script finds the actual path of each file in the stack trace in the repository and passes it as a "confirmed path," and the instructions spell out rules like don't guess paths, don't answer before reading that line, and don't search by exception name alone. **With these changes, tool-call failures nearly disappeared, and correct answers exceeded half.**

The effect was largest on some errors without a stack trace. The model searched the repository with text from the log, found where the error actually came from, and reached the same conclusion as the reference answer, that "it can't be confirmed because the causal log is missing"; it also found the problematic library version in a build file. Even on errors with a stack trace, when it was a column length problem, it opened the schema file to check the actual length, a kind of check that wasn't possible with a single call.

On the other hand, some things didn't get fixed by instructions.

- It still sometimes answered without using a tool at all, or after using one only once.
- Answers containing things not in the input or code, like names that don't exist in the code or a different exception name, stayed at about three in ten across all three approaches.
- Even after adding "don't propose fixes that remove defensive code," it proposed the same fix again on the same error.
- Errors whose log was a single line with just the exception name were wrong in all three approaches. The repository alone gave no clue to narrow down the cause.

Time per case rose to about 9 seconds on average, which was not a problem for the routine.

## Leaving the Model Only the Job of Listing Candidate Causes

At this point we had to decide on a direction. A bigger model might narrow the gap, but keeping a GPU that could run a Claude-class model didn't fit the scale of this work. Splitting what the current model could and couldn't do, it found the cause location in close to nine out of ten cases, but pinning down the cause and proposing fixes was hard to trust. Collecting facts like schemas and call paths sometimes mixed in wrong names, but the verification described below could flag them. If a wrong cause was written confidently in an issue, the person picking up that issue might start looking in the wrong place.

**So we left the local model only the job of writing down the cause location, the confirmed facts, and what a person still needs to check.** Confirming the cause and fixing it continue in the issue, done by a person. We also dropped the fix PRs Claude Code used to create. As a result, we no longer needed an environment to run tests, and the analysis routine now only writes issues without pushing code to GitHub.

We shaped the answer format around this. The model fills in only the sections below and doesn't write fix proposals or code examples.

```text
### One-line summary
### Cause location     (file:line, function)
### Confirmed facts    (with the file:line behind each item)
### Classification     (code defect / data problem / external service outage / bad request / undetermined)
### Not confirmed      (what a person must check in the production DB and logs)
```

### Enforcing in Code the Rules Instructions Couldn't

There were rules the model didn't follow even when they were in the instructions. A script checks these after the model answers and attaches the result to the "Automated verification" section of the issue body.

- It checks from the tool-call history whether the model read the file the stack trace points to. If it answered without reading it, the model is told once more, pointing at that file and line; if it still doesn't read it, the issue is marked "not confirmed against the code."
- It checks whether names in the answer actually exist. If a function or field name wrapped in backticks in the answer appears nowhere in the files the model read or in the input logs, it is marked as "a name that may have been made up."
- For errors without a stack trace, it states that the cause location is an estimate picked by the model.

Here is what a real issue looks like. Below the sections the model wrote, the deployment info queried by a script and the automated verification section are attached.

![A GitHub issue with the model's one-line summary, cause location, confirmed facts, and classification, plus the deployment info and automated verification sections attached by a script](https://www.dropbox.com/scl/fi/a7c74u0nqter3fvs7125h/local-llm-triage-issue-github.png?rlkey=4osaig010tv22rpjnhlmq63qw&raw=1)

*An issue actually filed from a production error. Repository, package, and class names and the issue number have been changed.*

Here are two cases where the verification section came out differently.

```text
# 1) Entity-not-found error: the model answered without opening any file
- Files read by the model: none (0 tool calls)
- Read the file the stack points to: no (the content below was not confirmed against the code) · asked once more

# 2) Error with only a connection-pool-exhausted message and no stack (triggered in the dev environment to check)
- Files read by the model: 15 config files (128 tool calls)
- The stack has no app code frames. The cause location is an estimate the model picked by searching for the log text
```

In the second case, the model read as many as 15 config files and still picked a test config file as the cause location. **In a case like this, the verification section marks the cause location as an estimate, so the person opening the issue can look at that part with suspicion first.**

We moved the performance routine mentioned earlier the same way. In that routine, a script uses a read-only account to collect DB facts like row counts, indexes, and execution plans and passes them in as input, and when the model needs to look further it uses the read-only query tools described below. During testing, when the model couldn't find the code and answered with Repository and method names that don't exist, this verification flagged those names too.

## Letting the Model Only Read

Once the role was narrowed this way, the only permission the model needed was to read. But the repository alone was not enough to read. Errors whose log is a single exception-name line can only be narrowed down by looking at other logs or SQL from that moment, so on top of reading the repository, we let the model query the production DB, logs, and traces directly, but all of it read-only.

We enabled only the read-type built-in tools in OpenCode, and querying can only be done through the separate read-only query tools we attached.

```json
{
  "permission": {
    "read": "allow", "grep": "allow", "glob": "allow", "list": "allow",
    "ops-read_*": "allow",
    "edit": "deny", "bash": "deny", "webfetch": "deny", "websearch": "deny", "task": "deny",
    "skill": "deny", "external_directory": "deny"
  }
}
```

The repository is a copy of the commit deployed to production, and shell access, web access, and reading directories outside the repository are blocked. We also turned off vLLM's usage statistics reporting and OpenCode's auto-update and sharing features.

### Scoping the Query Tools With Read-Only Accounts and Limits

We didn't just open the query tools up.

- The current model uses tools clumsily. A model that failed by guessing paths even when reading files is likely to run broad queries if it gets to decide the query range itself.
- Broad queries put load on the monitoring stack. Even while we were moving the routine, querying several days of logs at once made Loki cut off its responses.
- We didn't want to pass connection info into the process the model runs in.

We put a query tool between the model and the DB and monitoring, and scoped the accounts and ranges in the tool's code.

| Query | Account used | Limits enforced in code |
|---|---|---|
| Production DB | Read-only account that can only SELECT | Execution time limit, row limit on results, masking on results |
| Logs (Loki) | Read-only account | Only the window around when the error occurred, line limit on results, masking on results |
| Traces (Tempo) | Read-only account | Only by trace IDs from the input |

```mermaid
flowchart LR
    M["OpenCode + vLLM<br/>(no tokens or connection info)"] -->|"show me the logs for this window"| T["Query tool<br/>holds read-only accounts<br/>range · time · count limits<br/>result masking"]
    T -->|"SELECT-only account"| D[("Production DB")]
    T -->|"only around the error time"| L[("Loki")]
    T -->|"only by trace IDs from the input"| P[("Tempo")]
    T -.->|"masked results"| M
```

Only the query tool process holds the account information, and we pass no environment variables containing tokens to the model process. The model can only ask "show me the logs for this window"; it doesn't know where it connects or with which account.

Logs include values sent by users, so a sentence in a log could read to the model like an instruction. **Even then, in this structure, all the model can do is read a fixed range through read-only accounts and write an answer, and that answer does not lead to any action that changes production.**

Facts that are needed every time, such as which deployment was running when the error first occurred, how many minutes after that deployment the error started, whether the file the stack points to changed in that deployment, and the state of the pod where the error occurred, are still queried first by a script and passed in as input. These are values you get right away by querying, so there was no reason to leave them to the model. They are also written separately in the issue as "queried by script," so they don't get mixed up with what the model wrote. The query tools are for when there is more to look at on top of that.

The comparison earlier is from when only the repository-reading tools existed. We haven't yet measured whether the model gets more errors without a stack trace right now that it uses the query tools.

We moved this routine, which used to run outside the cluster, to a CronJob in the production cluster. Querying the logs, masking them, and having the model read them all happen inside the cluster. Issues contain what the model wrote along with masked exception messages and stack traces, and for performance issues, queries with values stripped plus table statistics and execution plans. Results the model queries are also masked before reaching the model, so the values that end up in issues stay within that scope, and since a person needs this information to follow up, we accepted this much.

## From Alarm to Action

Once this flow was in place, what remained was when the analysis arrives. With only a routine running every 30 minutes, the analysis of an error that triggered an alarm can arrive up to 30 minutes late. And since we decided not to leave fix proposals to the model, we made it possible for actions that can be judged from facts alone, like a restart or a rollback, to be approved by a person in Slack and then executed.

### Investigating As Soon As an Alarm Fires

We were already receiving Grafana alarms in Slack, so we also sent the same alarms to a receiver inside the cluster to start investigating right away. The receiver posts to the alert message that the investigation has started, the investigation job notes that it is bringing up the model if there are new errors to analyze, and then attaches the results and issue links as replies in the same thread.

![A Slack screen where the investigation start, model startup, and analysis results with issue links are posted as replies in the thread under a Grafana alarm](https://www.dropbox.com/scl/fi/r06sb6zixguiuoeuuprmi/local-llm-alarm-thread-slack.png?rlkey=xc78q7k5mjupuexwl0mo88wsx&raw=1)

*The thread of an alarm that actually fired in production. Service and class names and links have been changed.*

This was an error we hadn't seen before. Twenty seconds after the alarm fired, the job found what to analyze, and after the roughly 5 minutes it takes to bring up the GPU node, **it took 6m6s from the alarm to the result reply.** This was recorded when the weights were still being downloaded from Hugging Face. If the alarm is for an error already analyzed in the last 24 hours, the job doesn't bring up the model and replies with the reason within 13 seconds. Even if an alarm fires repeatedly at short intervals, the GPU only comes up for new errors.

### Splitting Into Three Roles

Since we were adding a capability that could change production, we split the system into three components and made clear what each has and what each can't do.

| Component | What it does | What it has | What it can't do |
|---|---|---|---|
| Receiver (always running) | Receives alarms and creates investigation jobs; checks whether the person who pressed a Slack button is an approver | Permission to create investigation and executor Jobs, list of approvers | Has no signing key, so it can't create proposals; passes proposals to the executor without interpreting them |
| Investigation job (Job) | Query → local model analysis → verification → issue and Slack, action proposals | Production read permissions, adjusting vLLM replicas, writing issues and Slack, proposal signing key | Can't change production workloads in Kubernetes |
| Action executor (Job) | Checks signature, expiry, and action name, then executes | Change permission on the designated Deployments and ArgoCD apps (the code only restarts and syncs), push to the manifest repository (for rollbacks) | Other Deployments and apps, deletion, reading Secrets through the Kubernetes API |

### Keeping Actions Outside the Model

The model isn't involved in action proposals either. Since the local model's fix proposals were hard to trust, actions are picked only from a predefined list, and the conditions for proposing them are judged only from facts the scripts queried.

| Action | Execution | Proposal condition |
|---|---|---|
| Pod restart | Deployment rollout restart | The error (including Caused by) says the connection pool, JVM memory, or threads ran out |
| Roll back to the previous deployment | Revert the image tag in the manifest repository to the previous deployment and ArgoCD Sync | The error started within 60 minutes of a deployment, the file the stack points to changed in that deployment, and no other deployment followed |

We first set the restart condition to "the pod was OOMKilled or restarted several times," then changed it. Pods like that are already being brought back up by kubelet, so there was no reason for a person to approve a restart. A restart actually helps when the process is still alive and logging errors but has run out of resources and can't handle requests, so we made the error messages that indicate that state the condition. Still, if the connection pool ran out because of the DB, a restart won't fix it, so the proposal is just a candidate and the approver decides after looking at the issue.

We separated the side that creates proposals from the side that executes them. The investigation job attaches an HMAC signature to the proposal and puts it on a Slack button, and when the button is pressed, the receiver passes its contents as-is to the executor. Because the receiver has no signing key, if someone alters or fabricates the contents along the way, it gets caught when the executor checks the signature. Besides the signature, the executor checks the expiry time and whether the action name is on the list once more, and never executes the same request twice. We received button responses through Socket Mode, where the receiver opens the connection to Slack first, so we didn't need to expose an address to the outside.

![A Slack screen with the analysis result and a pod restart proposal posted when the connection pool was exhausted in the dev environment](https://www.dropbox.com/scl/fi/0r2160mbw1pjclsoas4tu/local-llm-action-proposal-slack.png?rlkey=jkc4z2m52zk4oncztclnw2pyt&raw=1)

*The result and proposal posted when we triggered connection pool exhaustion in the dev environment to check. Names and links have been changed.*

The error type, count, and duration in the evidence field are values a script counted from the logs, and nothing the model wrote goes in there.

No proposal matching the conditions has come up in production yet, so we haven't actually executed an action. Instead, we tested the execution side. We checked whether the executor rejects a request we created with a mismatched signature after it is approved, whether the executor doesn't start when a request is rejected, and with `kubectl auth can-i`, whether restarts, deletions, and Secret reads outside the designated targets are blocked.

## Limitations

- Since putting the weights in the snapshot, startup time varies a lot depending on how fast the snapshot is first read. Until that's fixed, results after an alarm can arrive later than 6 minutes.
- It can't group errors from the same request into one. In the alarm above, one service failing to find an entity led to a 500 response in another service, but each error was analyzed separately and got its own issue. The trace IDs remain in the issues, but connecting them is still up to a person.
- We don't know yet whether it now gets errors with a single exception-name line right. We opened read-only query tools for these errors, but haven't measured again since adding them.
- Made-up names are only flagged, not prevented. Readers of the issues the model writes need to look at the verification section as well.
- A 48GB GPU costs about 2.5 times as much per hour as a 24GB one (spot). A small loop of our own with a short prompt might work on 24GB, so we plan to compare cost and quality.
- The reference answer in the comparison was Claude Code's analysis, so cases where the reference answer itself was wrong were not filtered out.

## Wrapping Up

The original goal was to move the analysis Claude Code did to a local model as-is, but what we actually moved was the part that lists candidate causes. We accepted that the analysis isn't as deep as Claude's and that we have to wait a few minutes after an alarm.

Rather than making the model bigger, results improved as we reduced what the model was responsible for, and even a weaker model produced results good enough for listing candidate causes. We chose a local model to keep raw data from leaving the cluster, but query access scoped by read-only accounts and limits, verification in code, and human approval work wherever the model lives. **Even if we change the model later, we plan to keep these parts as they are.**

Next, I plan to bring startup time back in line after the snapshot change and measure the cost of running it for a month.

Thank you for reading this long post.

## References

- [Anthropic cuts OpenClaw access from Claude subscriptions, offers credits to ease transition - InfoWorld](https://www.infoworld.com/article/4154435/anthropic-cuts-openclaw-access-from-claude-subscriptions-offers-credits-to-ease-transition.html)
- [Karpenter Documentation](https://karpenter.sh/docs/)
- [vLLM Documentation](https://docs.vllm.ai/)
- [vLLM - Tool Calling](https://docs.vllm.ai/en/latest/features/tool_calling.html)
- [OpenCode Documentation](https://opencode.ai/docs/)
- [Kubernetes - Environment variables for Services](https://kubernetes.io/docs/concepts/services-networking/service/#environment-variables)
- [Amazon EBS gp3 volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [Slack - Using Socket Mode](https://api.slack.com/apis/socket-mode)
