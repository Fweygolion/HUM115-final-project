
**[Home](./) · [The Job](the-job.md) · [Analytical Research](analytical-research.md) · [Emotive Language](emotive-language.md) · [Questionable Cause](questionable-cause.md) · [Conclusion](conclusion.md) · [Works Cited](works-cited.md)**

---

# Concept 3: Questionable Cause

## What Boss Says

> "When a person assumes, without sufficient evidence, that one thing is the cause of another, that person is committing the fallacy of questionable cause."
>
> — Boss, 2024, p. 156

## What It Means

Boss explains that "our brains tend to impose order on how we see the world," so we "see" cause-and-effect even when it isn't there (Boss, 2024, p. 156). The most common version is the **post hoc** ("after this") fallacy: assuming that because one thing happened *before* another, it must have *caused* it.

Boss's own example is the student who wore a red sweater, aced the exam, and decided the sweater was lucky (Boss, 2024, p. 156). It sounds silly, but we do the same thing constantly.

In my own words: **"It happened right after" is a clue, not a conclusion.** Timing tells you where to start looking. It doesn't tell you what you'll find.

## Why It's Significant

In IT, almost everything happens "right after" something else. Updates install overnight, configs get pushed, users click things. When a system breaks, the most recent change gets the blame by default, whether it earned it or not.

This is another one of those **unanticipated problems** for people new to the field. You'd think troubleshooting is mostly technical knowledge. A lot of it is actually discipline: not grabbing the first explanation that *feels* right. Boss also notes that self-serving bias, our sense that we're in control, makes us more prone to this fallacy (Boss, 2024, p. 156). When you're the tech on the ticket, you *want* a quick, clean answer, and that's exactly when you're most likely to accept a bad one.

## Cyber Example: "It Broke After the Update"

Picture this ticket:

> **Ticket #4471:** *"Windows updates installed last night. This morning nobody on the second floor can get on the network. The update broke it. Please roll it back ASAP."*

### The Assumption

The user (and maybe your own gut) has already solved it: update first, outage second, so the update did it. That's textbook post hoc reasoning. The timing lines up, so the cause feels obvious. But "the update broke it" is a theory with zero evidence behind it yet.

### How I'd Actually Investigate

The IT field already has a built-in defense against this fallacy. CompTIA's troubleshooting methodology, which shows up in nearly every CompTIA certification, says to identify the problem, **establish a theory of probable cause**, and then **test the theory** before changing anything ([CompTIA, n.d.](https://www.comptia.org/en-em/blog/use-a-troubleshooting-methodology-for-more-efficient-it-support/)). In practice, for this ticket:

- **Check the scope.** Is it every machine on the second floor, or only the ones that got the update? If machines that *didn't* update are down too, the update theory is already dead.
- **Ask what else changed.** Updates aren't the only thing that happens overnight. Was a switch rebooted, a firewall rule pushed, a DHCP scope changed? Did a certificate expire?
- **Read the timeline.** Check logs to see exactly when connectivity dropped versus when the update finished. "Last night" and "this morning" leave a lot of room.
- **Test on one machine.** If the update is still a suspect, roll it back on *one* test machine. If that machine comes back and the others don't, you've got evidence. If it stays down, you just saved yourself from rolling back the whole floor for nothing.
- **Work the layers.** Start at the bottom: link lights, cables, switch port, IP address, DNS. A dead switch upstairs takes out the whole floor no matter what Windows did.

### Why Jumping to Conclusions Leads to the Wrong Fix

Say you skip all that and roll back the update across the floor. Three bad things happen:

1. **The network is still down**, because the real cause (say, a failed switch) was never touched.
2. **You've removed security patches**, reopening whatever vulnerabilities that update closed. In cybersecurity, that's a real cost, not just wasted time.
3. **You've lost hours**, and now you're troubleshooting from scratch with users even more frustrated.

### The Other Side: Sometimes the Update Really Did It

Questionable cause doesn't mean "the update is never the problem." On July 19, 2024, a faulty CrowdStrike update affected about 8.5 million Windows devices worldwide ([Weston, 2024](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/)), grounding flights and disrupting hospitals and banks. In that case, the update *was* the cause. Mac and Linux machines weren't affected, and CrowdStrike later published a detailed root cause analysis showing how the faulty file got past its checks ([TechTarget, 2024](https://www.techtarget.com/whatis/feature/Explaining-the-largest-IT-outage-in-history-and-whats-next)).

That's the point. The difference between the CrowdStrike call and the ticket above isn't the conclusion. It's the **evidence**. A good tech doesn't assume the update is guilty *or* innocent. They prove it.

---

## Sources

Boss, J. A. (2024). *THINK: Critical thinking and logic skills for everyday life* (2024 release). McGraw Hill.

CompTIA. (n.d.). *Use a troubleshooting methodology for more efficient IT support*. [https://www.comptia.org/en-em/blog/use-a-troubleshooting-methodology-for-more-efficient-it-support/](https://www.comptia.org/en-em/blog/use-a-troubleshooting-methodology-for-more-efficient-it-support/)

TechTarget. (2024). *Explaining the largest IT outage in history and what's next*. [https://www.techtarget.com/whatis/feature/Explaining-the-largest-IT-outage-in-history-and-whats-next](https://www.techtarget.com/whatis/feature/Explaining-the-largest-IT-outage-in-history-and-whats-next)

Weston, D. (2024, July 20). *Helping our customers through the CrowdStrike outage*. Microsoft. [https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/)

---

[← Previous: Concept 2: Emotive Language & Manipulation](emotive-language.md) · [Next: Conclusion →](conclusion.md)
