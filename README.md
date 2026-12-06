# vast.ai vs runpod: which has the lower median GPU price, where storage and bandwidth cancel the savings, and when RunPod is the better pick (per-GPU price table and decision rules)

Vast.ai's median on-demand rate for an A100 SXM is **$0.72/hr**, against $1.39 on RunPod Community and $1.79 on RunPod Secure. RunPod Community comes back cheaper on the RTX 4090 ($0.34 vs $0.45), the H100 PCIe ($1.99 vs $2.47) and the B200 ($5.98 vs $8.63). For anything serving users in production, RunPod Secure is the sensible default, and the hourly rate is not why.

What follows is the per-GPU snapshot with dates attached, the 100-hour math, the storage and bandwidth charges that routinely reverse the comparison, and a set of rules by workload so you can stop reading once you find yours.

> **Most readers deciding this week:** renting an A100 or H100 for a job that checkpoints, filter Vast.ai to Secure Cloud or hosts at 95%+ reliability and check the host's bandwidth rate before confirming. Serving an app to users, use RunPod Secure.
> 👉 [Check Vast.ai's current GPU prices](https://vast.ai/pricing?ref_id=893641)

## Vast.ai doesn't sell plans. It sells four ways to rent the same GPU

Vast.ai's official pricing page has no subscription tiers, no Basic or Pro, and no monthly commitment. Hosts set their own rates and compete, so the platform publishes four rental models instead. This is the whole menu.

| Rental model | What you get | Discount and catch | Start |
| --- | --- | --- | --- |
| **On-demand** | The host's fixed rate, resources guaranteed for the rental period, maximum duration printed on the offer card | Nothing cheaper by default. You shop the marketplace for a better host | [Browse on-demand offers](https://vast.ai/pricing?ref_id=893641) |
| **Interruptible** | Bid-based, lowest priority on the machine | Often 50%+ cheaper than on-demand. Paused when outbid or when an on-demand renter wants the card. Data is preserved, the instance stops working | [See interruptible rates](https://vast.ai/pricing?ref_id=893641) |
| **Reserved** | Prepay an on-demand instance, keep the same high priority | Up to 50% off based on commitment length. Credit is locked to that instance, and cancelling early only partly refunds | [Compare reserved pricing](https://vast.ai/pricing?ref_id=893641) |
| **Serverless** | Autoscaling GPU endpoints, billed per second | No surcharge on top of worker cost. Inactive or still-recruiting workers bill storage and bandwidth only | [Open the Vast.ai console](https://cloud.vast.ai/?ref_id=893641) |

Vast.ai doesn't publish a discount table for reserved terms. "Up to 50%" is the entire claim, so treat the upper bound as marketing and the actual quote as whatever the console shows when you convert an instance.

Underneath those four models sit two tiers of hardware. The open marketplace is independent hosts, and each machine carries a reliability score. Secure Cloud is vetted data-centre partners, and it is the only tier with HIPAA support and a BAA. One detail that rarely makes it into comparison posts: **Community and Verified hosts keep Docker host access**, so the operator can inspect container processes, mounted volumes and filesystem state. If that sentence changes your plans, you want Secure Cloud or a managed provider.

## Per-GPU prices, on-demand, one snapshot

Median Vast.ai offers against RunPod's published rates, USD per GPU-hour.

| GPU | Vast.ai median | RunPod Community | RunPod Secure | Cheaper |
| --- | --- | --- | --- | --- |
| RTX 3090 24GB | $0.21 | $0.22 | $0.50 | Vast.ai by a cent |
| RTX 4090 24GB | $0.45 | $0.34 | $0.89 | RunPod Community |
| RTX 5090 32GB | $0.62 | $0.69 | $1.19 | Vast.ai |
| A100 PCIe 80GB | $0.67 | $1.19 | $1.79 | Vast.ai |
| A100 SXM 80GB | $0.72 | $1.39 | $1.79 | Vast.ai |
| H100 PCIe 80GB | $2.47 | $1.99 | $2.89 | RunPod Community |
| H100 SXM 80GB | $2.67 | $2.69 | $3.99 | Vast.ai by two cents |

Vast.ai figures are the median of rentable on-demand single-GPU offers from its public offers API at 11:03 CET on 11 November 2026. RunPod figures are from its pricing page, checked 20 November 2026. A median means half the offers were cheaper and half were more expensive. It is not the lowest price on the marketplace, and Vast.ai's floor prices usually belong to new hosts or machines with lower reliability scores.

Read the last column carefully. The Vast.ai advantage is concentrated in the A100 line, where it is roughly half of RunPod Community. On the H100 SXM the two are two cents apart, which is noise. On consumer cards and on H100 PCIe, RunPod Community is the cheaper option, and the RTX 4090 gap is not small in percentage terms.

Two cards fall outside that snapshot. RunPod lists the **B200 180GB at $5.98 Community / $7.99 Secure**, while a separate early-November Vast.ai dataset put the 192GB B200 median at $8.63. RunPod also lists the **H200 141GB at $3.59 Community / $5.29 Secure**, and the Vast.ai data checked here contains no H200 median, so there is nothing honest to set against it.

For the RTX PRO 6000, Vast.ai starts at **$1.07/hr** against $1.69 Community and $2.09 Secure on RunPod, on October 2026 pricing.

Marketplace rates move hourly. Confirm in the console before you plan a budget around any number above.

## What 100 hours actually costs, and the $43 question

Multiply the table by 100 and the shape of the decision gets clearer.

| Workload, 100 hours | Vast.ai median | RunPod Community | RunPod Secure |
| --- | --- | --- | --- |
| RTX 4090 | $45 | $34 | $89 |
| A100 SXM | $72 | $139 | $179 |
| H100 SXM | $267 | $269 | $399 |

At 100 hours the A100 gap is large enough to justify testing both. At 10 hours, setup and migration time can cost more than the GPU saving, which is the part the per-hour table hides.

Then there's the line item most comparisons skip. Every Vast.ai offer card prices storage and bandwidth separately, at rates the host chooses, and those rates are not standardised across the marketplace. A cheap GPU attached to expensive bandwidth can cost more than the RunPod pod you were about to avoid.

Work it through on two published examples. Take a job that bills **$283 on RunPod** and $240 for the GPU portion on Vast.ai: Vast.ai only wins if the host's storage and bandwidth together come in under **$43**. Take 100 hours of A100 SXM on RunPod Community at $1.39 plus $14 of storage, which is **$153**; the same 100 hours at Vast.ai's $0.72 median is $80, leaving **$73** of headroom before the marketplace option loses. Those are editorial estimates built from list prices, not benchmarks, but the arithmetic is the point: the GPU rate is one of three numbers.

RunPod's structure is easier to forecast. It charges nothing for ingress or egress on common workflows, and network volumes can be detached from one pod and mounted on another, or on every node of a cluster at once. Vast.ai has no equivalent to a transferable network volume, and its persistent storage options vary by host configuration.

Two more costs that don't appear in either price table: a pod left running between experiments keeps billing, and driver, CUDA, container and model download time is real engineering time on both platforms.

👉 [See the storage and bandwidth rate on each live Vast.ai offer](https://vast.ai/pricing?ref_id=893641)

## Reliability, preemption, and what happens when the credit runs out

Vast.ai's reliability score is the number to check before you rent, and **every machine starts at 60%**. Vast.ai's own guidance is to pick 95% or higher for work that matters. A 60% host at $0.40 is not cheaper than a 95% host at $0.72 if the job has to be rerun.

Interruptible instances get paused, not destroyed, when a higher bid or an on-demand renter takes priority. Data stays on the volume, the instance stops functioning, and it resumes automatically when priority returns. That makes interruptible workable for hyperparameter sweeps and preprocessing, and unworkable for anything serving requests.

On the RunPod side, two policy changes matter more than any spec sheet. RunPod's documentation says it is **no longer accepting new Community Cloud hosts**, though existing capacity stays available. That caps future hardware growth on the cheap tier, which can affect both availability and price over time. Separately, **savings plans are no longer purchasable**; plans bought earlier run to expiry. RunPod's rate card is now on-demand, billed per second, with a $10 minimum to start, a requirement for at least an hour's worth of credit for the chosen configuration before a pod deploys, and a default spend cap of **$80/hour**.

Running out of credit behaves differently enough to plan for. RunPod stops every running pod. Data on a network volume survives; data on a pod without one is unrecoverable. Network volumes keep billing while the pod is stopped, and a long stretch at a zero balance can get the volume terminated too. Vast.ai stops the instance and releases the GPU. With a card on file it charges the card, restores the balance and keeps your data. Without one, the instance and its data are scheduled for deletion. Vast.ai also keeps billing storage on stopped instances until you delete them.

If you need a compliance paper trail, RunPod holds SOC 2 Type II, SOC 3 and ISO/IEC 27001:2022, runs active HIPAA, GDPR and NIS2 programmes, isolates containers per pod and worker, and offers RBAC with audit trails on Enterprise. Vast.ai holds SOC 2 Type 2 with reports under NDA, covers HIPAA with a BAA on Secure Cloud, and offers GDPR terms with a DPA.

## Decision rules

- **Serving an LLM API or app to users:** RunPod Secure. Fixed prices, T3/T4 data centres, serverless workers that scale to zero, no data transfer fees.
- **Training or fine-tuning an A100 or H100 on a budget:** Vast.ai. Filter to Secure Cloud or 95%+ reliability, read the bandwidth rate, and use interruptible if the job checkpoints.
- **Stable Diffusion or ComfyUI on a 4090 or 5090:** RunPod Community at $0.34 and $0.69 an hour beats the Vast.ai medians, and pulling models costs nothing in egress.
- **Moving large models or datasets regularly:** RunPod. No ingress or egress fees, and network volumes move between pods.
- **B200 workloads:** RunPod Community at $5.98 against Vast.ai's $8.63 median.
- **Multi-node distributed training:** RunPod. Self-serve Instant Clusters run from 2 nodes and 16 GPUs to 64 GPUs, with 3,200 Gbps between nodes on H100, H200 and B200, 1,600 Gbps on A100, plus managed Slurm and Ray. Connecting separately rented Vast.ai instances means configuring SSH or a VPN yourself.
- **Old or unusual cards:** Vast.ai. Its catalogue is wider, and it lists models RunPod doesn't carry.
- **Lowest possible price with tolerance for pauses:** Vast.ai interruptible, with checkpoints written to a volume or external storage.

## FAQ

**Is Vast.ai actually cheaper than RunPod?**
On the November snapshot, yes for the A100 line and marginally on the H100 SXM and RTX 5090. No for the RTX 4090, the H100 PCIe and the B200, where RunPod Community is lower. There is no single answer across the catalogue.

**Can you run production on a cheap marketplace host?**
You can, but pick the host rather than the price. A 95%+ reliability score and Secure Cloud membership are the two filters that matter, and Secure Cloud is the only Vast.ai tier that comes with a BAA.

**What happens when an interruptible instance gets outbid?**
It pauses. The data stays, the GPU is released to the higher bid, and the instance resumes when priority comes back. Anything without checkpointing loses the compute time, not the files.

**Do both charge for data transfer?**
RunPod charges nothing for ingress or egress on common workflows. Vast.ai bills per byte at rates each host sets, so the cost is real and varies by machine.

**How much do I need to start?**
RunPod's minimum is $10. Vast.ai requires credits on the account before any instance starts, and storage keeps billing on stopped instances until they're deleted.

## Picking between them

If your job finishes and checkpoints, rent the cheapest reliable A100 or H100 you can find on Vast.ai, and put the difference against the storage and bandwidth line on the offer card. If people or applications depend on the output, pay RunPod Secure for the fixed rate and the predictable bill.

Two things to confirm before you click rent on Vast.ai: the host's bandwidth price per GB, and a reliability score of 95% or above for anything you can't afford to rerun. Both are visible before you confirm, and either one can flip the comparison.

👉 [Start with a single on-demand Vast.ai instance and check the full offer card](https://cloud.vast.ai/?ref_id=893641)
