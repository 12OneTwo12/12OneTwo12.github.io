---
title: "2026 in Review: Moving Servers and Handing Work to AI"
tags:
  - "retrospective"
  - "career"
  - "devops"
  - "ai"
  - "developer-life"
date: '2026-12-31'
draft: false
description: "A chronological look back at 2026: moving servers, upgrading versions, and putting AI into our service and into my own work. I also wrote down why I like infrastructure, and what I enjoyed and what worries me about working with AI."
---

Hello. I'm Jeongil Jeong, and I handle both backend and infrastructure at a proptech platform.

I wrote my [three-year retrospective]({{< relref "/blog/reflection/3-years-as-a-non-cs-startup-developer" >}}) in June, and here I am writing another one half a year later. That post covered how I became a developer, so this time I'll only go through what happened this year, in chronological order.

Looking back, I think I spent most of the year on two things: infrastructure work, moving servers and upgrading versions, and trying AI in our service and in my own work.

## First Half

### 2026.01 · Merging the services back together

The year started with [merging 11 separate services into one]({{< relref "/blog/architecture/msa-to-modular-monolith" >}}). The credits we had been receiving from GCP were going to run out in April, so I had to bring server costs down before then. The details are in the three-year retrospective.

### 2026.02 · Starting to hand work to AI

In February we launched [AI property recommendations]({{< relref "/blog/architecture/ai-property-recommendation-system" >}}), a feature that finds listings from a request like "Recommend a newly built apartment of around 100 square meters near Gangnam Station."

Around the same time I tried AI in my own work too. When an error alert came in, I had been reading the logs, finding the cause, and fixing it myself, and I [handed that job to AI]({{< relref "/blog/trends/openclaw-error-autopilot" >}}). Even when an error happened at dawn, the root-cause analysis and a PR were waiting when I got to work in the morning, so it was definitely convenient. But I must have been as worried as I was comfortable, because at the end of that post I had written this:

> If AI keeps advancing like this, what happens to junior developers like me?

I think I came back to this thought quite often throughout the year.

### 2026.03 · Cutting down the slow things

After merging the services, CI became the problem. On the migration PR, CI took 45 minutes. With everything merged into one application, the tests of every module ran at once. I switched the tests from process-level to thread-level parallelism so they could share the Context cache, adjusted the CI cache settings, and [got it down to about 10 minutes]({{< relref "/blog/backend/performance/ci-test-build-optimization" >}}).

This was also when I [brought an API that took 7 seconds down to 0.1 seconds]({{< relref "/blog/backend/performance/backend-api-performance-optimization" >}}). There was an index, but a calculation on the columns in the WHERE clause meant the query was reading all 1.2 million rows. I couldn't see it from the code alone, and only found it after running EXPLAIN.

### 2026.04 · Moving the servers

Timed with the end of the credits, I [moved our servers from GKE to AWS EKS]({{< relref "/blog/infrastructure/gke-to-eks-migration-after-startup-credits" >}}).

Once I started, there turned out to be far more to prepare beforehand than the move itself. Most of our existing AWS resources had been created by hand in the console, so there was no way to check from code what settings they had. So before creating EKS, I first brought the production DB and security groups that were already running into Terraform. Because they were production resources, any change showing up in the plan made me uneasy, and I checked again and again until it said "0 to change."

After that, I kept GKE running and set up EKS next to it, and switched domains over to EKS one at a time as each was verified. The main API was switched on April 15.

![Daily Compute Engine and Kubernetes Engine cost on the GCP billing page, dropping to almost zero after mid-April](/images/gke-to-eks/gcp-gke-daily-cost.png)

*GCP server cost. It drops to almost zero in mid-April.*

In the same month I also got the [ISTQB certification]({{< relref "/blog/reflection/istqb-ctfl" >}}). It had been bothering me that I'd been writing test code by feel all this time.

### 2026.05 · When I stopped looking at alerts

About a year after building the monitoring system, a strange problem came up. When an error alert arrived, I had started to skip it, thinking "probably that one again." When I did open them, most were errors that had already recovered on a retry.

The alerts were built so we would know about incidents first, and I, the person who built them, wasn't looking at them. So I [reset the alerting criteria]({{< relref "/blog/infrastructure/from-observability-to-reliability-slo-error-budget" >}}) around whether users had actually experienced a failure.

![Error Budget dashboard showing how much of the failure allowance for 30 days remains](https://www.dropbox.com/scl/fi/pns3umqkq06glaxmc8i8g/error-budget-dashboard.png?rlkey=4l3jjlf8ng7wngpycuw0cfkjv&st=rfk5vacz&raw=1)

## Second Half

### 2026.09 · The email I never saw

In early September, our finance manager asked why the August AWS bill was so high. When I checked, server costs had come out at nearly double the usual amount.

We hadn't added any servers, so I was puzzled at first. It turned out that standard support had ended for the EKS and MySQL versions we were using, and something called an extended support fee was being charged every day.

![Daily extended support charges in Cost Explorer: the same amount every day from late July, disappearing after September 2](https://www.dropbox.com/scl/fi/6zfavxrdlsn1uf59419dc/eks-upgrade-cost-explorer-extended-support.png?rlkey=2wcxkmubw9lpznuteqeuxowfb&raw=1)

AWS had sent a notice by email in advance. But that email had gone to an account that wasn't handed over cleanly when the person in charge changed, and checking who was reading that account was something I had been putting off.

[Upgrading the versions stopped the charges right away]({{< relref "/blog/infrastructure/eks-mysql-end-of-standard-support-upgrade" >}}), and I've since taken over that email account and manage it myself.

### 2026.10 · Rebuilding what I had built

In the fall, I ended up [rebuilding the AI recommendation feature]({{< relref "/blog/architecture/real-estate-integrated-agent" >}}) we had launched in February, starting from its structure. The trigger was a change in product planning. Going through the 128 customer questions the planning team had put together, I saw that what users wanted didn't end at finding an apartment complex. They asked about prices and brokerage fees for the complex they had found, and in many cases they eventually wanted to talk to a real estate agent. The existing structure made it hard to carry all of that through a single conversation, so we decided to rebuild it, and launched it on web and app in November.

![A conversation screen showing complexes near Seoul that match the conditions, on a map and as cards](https://www.dropbox.com/scl/fi/0c4fvueq1t0qdnmdyy6ls/agentic-search-suburbs.png?rlkey=jyracmrj42kwmfacq48tz0973&raw=1)

I think what I spent the longest on in this work was [how much to leave to the AI]({{< relref "/blog/architecture/real-estate-integrated-agent-llm-boundary" >}}). When the AI gets something wrong, the ones who actually lose out are the users. So the numbers shown on screen are produced by code, and a brokerage request only goes through after the user confirms it themselves.

### 2026.11 · Upgrading the nodes I had left behind

In September I had been busy stopping the urgent charges and left the nodes on the old version. In November I upgraded those nodes as well.

This time, while the nodes were rolling, I kept sending requests from outside and measured how many failed. I had scaled the Pods to two, so I assumed there would be no downtime, but in the first measurement 1 out of 89 requests failed. The cause turned out to be the order in which a Pod shuts down. I had definitely read about it in the docs, and still only understood it after measuring it myself. I repeated measuring and fixing a few more times and was able to [get all the way to 1.37]({{< relref "/blog/infrastructure/eks-node-upgrade-to-1-37-gateway-api" >}}).

In the same month I also improved the map queries. After moving the map, it took 0.7 to 1 second for markers to appear, and when I measured other real estate map services the same way, they were under 0.2 seconds. I [changed how the map queries data and added caching]({{< relref "/blog/backend/performance/making-map-queries-cacheable-with-tiles" >}}), and it now comes in at around 0.01 to 0.12 seconds.

### 2026.12 · Rebuilding the error analysis

The error automation I built in February had actually stopped once in the spring, because the pricing policy changed for the subscription it was connected to. I left it that way for a while, then rebuilt the same routine in November.

In December I went on to [run a model directly inside our own cluster]({{< relref "/blog/infrastructure/local-llm-on-demand-gpu-for-error-analysis" >}}) so that production logs wouldn't leave it. We were masking personal information, but I wasn't confident that masking alone could catch everything.

In February I had the AI fix the code and open a PR. This time I only let it go as far as listing candidate causes. Actions like a restart or a rollback only run when a person presses an approve button. For the record, no proposal meeting the conditions has come up in production yet, so I've never actually pressed that button.

![Error analysis result, a GitHub issue, and an action proposal with approve and reject buttons](https://www.dropbox.com/scl/fi/j5anrvqsjiea6r533l6eo/local-llm-cover-result-approval.png?rlkey=eid2yd27efhkrufmb5xsucxcb&raw=1)

## Looking Back

### Why do I like infrastructure?

Writing this out, I think I was most excited this year when I was doing infrastructure work.

When the DevOps engineer at my first company left and I took on infrastructure for the first time, I really knew nothing. I think the fun was in starting from knowing nothing and learning things one by one.

I also like that there are several ways to do the same thing. There are many tools and many approaches, and I enjoy thinking through why this particular technology is the one to choose. And when I've set something up solidly, it's satisfying to look at. It feels a bit like my own child. Of course, a feature I built myself feels like my own child too.

Still, I thought about what the difference is. I'm happy when I build a feature and users use it, but I think I'm even happier that people use a service I operate. Maybe that's why, although I enjoy designing the small details, I felt more rewarded when I designed at the level of the big picture.

### A year of working with AI

The best thing about working with AI this year was that opportunity cost and sunk cost dropped a lot. Normally, if you choose A and then see that the result is worse than B would have been, it's hard to move to B because so much has already gone into A. But now it takes so little time to get from a requirement to a result that making that choice has become much easier. I think that's also why we were able to decide in October to rebuild the AI recommendation feature from its structure.

There are things that worry me too. Some people say AI will bring a boom to this industry and that hiring will increase, but what I felt was a little different. Since a small team can now get the work done, companies may not be letting people go, but they seem to be gradually closing the door on new hires. Things are changing so fast that I can't really predict what comes next, and even if I work hard to keep up, if the room to stand in keeps shrinking, there may come a moment when I can't.

I haven't found an answer to the question I wrote in February. But I had long thought that even if many jobs disappear, the people who take responsibility and the people who do the final check and verification would remain, and this year I think I became a bit more sure of that. In my own case, every time I handed work to AI this year, the first thing I built was a confirmation card or an approve button. This is also one small, practical reason I like infrastructure. It feels like a position with more to be responsible for than when I was only writing features.

## Next Year

I always felt a sense of crisis, but I never wanted to quit this year. Whether the road gets narrower or wider, I don't think that's a reason to stop walking, so even without knowing the right answer, I'm going to keep following the direction I believe is right.

There's a saying that has stayed with me: "A happy person is someone who can be happy now." It's not that I don't worry, but worrying about the future doesn't solve anything now, so these days I'm grateful that I get to work.

Including this one, I wrote 27 posts this year. I plan to keep writing down what I do next year as well.

Thank you for reading this long post. I hope the year treated you well.
