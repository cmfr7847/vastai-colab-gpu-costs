# Vast.ai vs Google Colab: what each GPU hour really costs, when the free tier stops being enough, and what you give up by switching

If your job finishes inside 12 hours and you stay under roughly 30 GPU hours a week, Colab's free tier is still the cheapest option available, because it costs nothing. Past either limit the arithmetic changes fast. Public marketplace data from December 3, 2026 lists an RTX 4090 24GB on Vast.ai at $0.433/hr and an A100 80GB at $0.869/hr, both billed by the second, which makes a 12-hour 4090 run about $5.20.

The gap that pushes most people off Colab isn't the hourly rate. It's that a Colab subscription buys compute units at a rate Google doesn't publish, on a GPU Google doesn't promise to give you. Below is what each side actually delivers, what the switch costs you in setup work, and the five steps that move a notebook across.

> **Most readers comparing these two:** stay on Colab free until one job needs more than 12 hours or a week exceeds about 30 GPU hours. Then rent the specific card the job needs on Vast.ai, run it, and stop the instance. A 4090 at $0.433/hr and an A100 80GB at $0.869/hr are the two rates worth remembering.
> 👉 [See the current Vast.ai GPU listings and per-second rates](https://cloud.vast.ai/?ref_id=893641)

## How Vast.ai bills, and what the cards cost

Vast.ai has no subscription tiers. It's a marketplace where hosts set prices, you rent a specific machine, and the meter runs per second. Two rental types cover almost every use:

| Billing mode | How it works | Use it when |
| --- | --- | --- |
| On-demand | Fixed host price, runs until you stop it, no bidding | The job cannot tolerate interruption |
| Interruptible | Cheaper, bid-based, can be stopped when someone outbids you | Checkpointed experiments, short runs, anything you can restart |

GPU compute is only one line on the bill. Storage is charged for as long as the instance exists, including while it's stopped, and bandwidth is charged per byte at rates that vary by host. A $0.433/hr instance is not a $0.433/hr total if you leave a 200GB volume attached for a month.

These are the listed marketplace rates as of December 3, 2026:

| GPU | Listed rate | 12-hour run | 730-hour month |
| --- | --- | --- | --- |
| T4 16GB | $0.22/hr | $2.64 | $160.60 |
| L4 24GB | $0.252/hr | $3.02 | $183.96 |
| RTX 4090 24GB | $0.433/hr | $5.20 | $316.09 |
| A100 80GB | $0.869/hr | $10.43 | $634.37 |
| H100 80GB SXM | $2.587/hr | $31.04 | $1,888.51 |

Those are listing prices from one public measurement, not a rate card. Hosts set their own numbers and they move with supply: a price feed read in early November 2026 showed RTX 4090 offers with a median around $0.47/hr and the cheapest hosts quoting from about $0.14/hr, and 941 separate RTX 5090 offers. Treat any single figure as an entry point, not a guarantee.

The catalogue goes well past consumer cards. Vast.ai lists NVIDIA B200, H200, A100 and RTX 5090 machines, supports multi-GPU configurations, and lets you boot a custom Docker image instead of whatever framework version the platform chose for you. For a fine-tune that needs a specific CUDA build, that's the difference between working and not starting.

## What $0, $9.99 and $49.99 actually buy on Colab

Colab's free tier is a Jupyter notebook on a managed VM, and the limits are documented: notebooks run for at most 12 hours depending on availability and usage, and idle sessions get dropped at around 90 minutes. Free users get VMs with the standard memory profile, a single GPU per standard runtime, and no say in which GPU shows up.

The paid side is where the math gets opaque. Colab Pro is $9.99/month for 100 compute units; Pro+ is $49.99/month for 600 units, and extra units run $9.99 per 100. Google publishes no table converting units to hours, because the rate depends on the machine. Third-party tracking puts a T4 at about 1.76 units per hour, so 100 units is roughly 57 hours of T4 time, and an A100 at roughly 15 units per hour, or about 7 hours per 100 units. One independent check in July 2026 measured 100 units lasting about 19 hours on a 40GB A100, with users reporting higher burn rates from late October. The direction is consistent even where the exact number isn't: an A100 on Colab costs somewhere around $1.25 to $1.50 per hour once you divide subscription price by hours delivered, and it can cost more than that if rates have drifted up.

Two more things worth knowing before you plan a week around a subscription:

- **The GPU is not reserved.** A100-class hardware needs a paid plan, and allocation depends on "availability and your usage patterns." Paying for Pro+ does not stop the system from handing you a T4. Google's own FAQ says Colab provides resources free in part "by having dynamic usage limits that sometimes fluctuate, and by not providing guaranteed or unlimited resources."
- **The 24-hour figure belongs to Pro+ only.** Pro+ supports continuous execution for up to 24 hours with the browser closed, provided you have enough compute units. The free tier's 12-hour cap is a different limit on a different plan, and neither is a reservation.

When you need a guaranteed GPU, Google's FAQ points away from Colab entirely, toward GCP Marketplace, Colab Enterprise or a local runtime. That's the honest answer to "can I get an A100 whenever I want": not on Colab.

## What a job costs on each side

Take a 40-hour A100 fine-tune. On Vast.ai at $0.869/hr it runs $34.76, before storage and bandwidth. On Colab, 40 A100 hours at roughly 15 units per hour consumes 600 units, which is exactly one month of Pro+ at $49.99 — and that assumes you get the A100 for every one of those hours. If the scheduler hands you a T4 instead, the job takes longer, burns units more slowly, and finishes later than the deadline you had in mind.

Shorter jobs show the same shape with smaller numbers. A 12-hour RTX 4090 run is $5.20 on Vast.ai. A 40-hour 4090 run is $17.32, which on Kaggle's roughly 30 GPU hours per week would eat more than a week of quota and wouldn't fit in one session at all.

The comparison isn't purely per-hour, and it's fair to say so. Colab's $9.99 and $49.99 include a managed environment, Google Drive mounted at `/content/drive`, and real-time notebook sharing that works without installing anything. You're paying for convenience on top of compute. The question is whether that convenience is worth a per-hour premium and an unpredictable card.

👉 [Compare Vast.ai's live per-second rates for the card your job needs](https://cloud.vast.ai/?ref_id=893641)

## What switching actually costs you

Renting a marketplace GPU hands you a machine, not a service. Four things change:

**You build the environment.** Colab preinstalls most of what a notebook needs. On Vast.ai you pick a template or a Docker image, then install the CUDA version, system libraries and drivers that Colab's sandbox wouldn't let you touch. That's the point of the platform, and it's also an hour of work the first time.

**Real-time collaboration isn't default.** Sharing a notebook is easy; editing it together requires the JupyterLab collaboration extension. Colab does this out of the box, and that gap matters if you work with other people in the same notebook.

**Interruptible instances end early.** That's the trade for the lower rate. Checkpoint to persistent storage rather than the instance disk, and check the offer's rental lifetime before launching anything that runs for days. Vast.ai has no fixed notebook session timeout, but every offer has a rental lifetime and an interruptible rental can be outbid.

**Provisioning has historically been slower than Colab's.** A third-party review from December 2022 recorded instances taking noticeably longer to come up than Colab, a site that felt unpolished at the time, and signup credit that ran out before setup finished. That's a four-year-old experience on a platform that has changed since, so weigh it as history rather than a current complaint. The same review measured the thing that matters more: an A6000 on Vast.ai finished an 8-hour training run within a few minutes of a local A6000 of the same model, because the rented GPU isn't shared during your billing window.

One warning specific to the migration route. Vast.ai's own docs describe a hack that makes a remote GPU look local to Colab through SSH port forwarding, and then list its failure modes: close the browser and you may not be able to reopen the session, you have to restart Jupyter over SSH for a new token, and you may end up re-running every cell. The docs also note that free Colab has no in-browser terminal, while a Vast.ai Jupyter instance always does. Running the notebook directly on the Vast.ai instance avoids the forwarding layer altogether, which is why it's the recommended path.

## Moving a Colab notebook to Vast.ai

1. In Colab, go to File > Download > Download .ipynb. You get a portable file with every cell intact.
2. Launch a Vast.ai Jupyter instance from the PyTorch template, choosing a card sized to the job: an A100 80GB for fine-tuning, an RTX 4090 for smaller models and prototyping.
3. Upload the notebook into Jupyter.
4. Mount a persistent volume for datasets and checkpoints. Anything left on the instance disk disappears with the instance.
5. Replace every `/content/drive/...` path with the mounted volume's path, then run the notebook. Model code and the training loop stay exactly as written.

The `google.colab` imports and `drive.mount()` calls won't exist outside Colab, so plan to fetch data with `wget` or `scp` on the first run.

👉 [Start a Jupyter instance on Vast.ai and upload your .ipynb](https://cloud.vast.ai/?ref_id=893641)

## Which one fits your workload

The rules are short enough to apply without re-reading anything:

- **Under 12 hours per job and under about 30 GPU hours a week:** stay on Colab free. Nothing beats zero, and the 90-minute idle disconnect is manageable if you keep the tab alive.
- **A single job longer than 12 hours:** Vast.ai, because Colab's free cap is a wall and the paid Pro+ background execution tops out at 24 hours with enough units.
- **You need a specific card:** Vast.ai, where you pick the model and host instead of hoping the scheduler gives you an A100. Colab doesn't guarantee hardware on any plan.
- **You need a guaranteed GPU for production:** neither platform is a reservation. Google's own documentation points to GCP, Colab Enterprise or a local runtime for guaranteed resources.
- **You want the cheapest paid hour for a one-off run:** Vast.ai's marketplace undercuts the effective per-hour cost of Colab's compute units on A100-class hardware. For reference, RunPod's Community tier lists a 4090 at $0.34/hr and its Secure tier at $0.89/hr, so the spread between marketplace and managed pricing is real across providers.

Two things to confirm before you click rent. Check the offer's rental lifetime, since it caps how long the instance can run. And sync anything you can't recompute to persistent storage before starting a long job, particularly on an interruptible rental.

👉 [Check what your card costs on Vast.ai right now](https://cloud.vast.ai/?ref_id=893641)
