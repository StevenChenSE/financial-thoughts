---
layout: post
title: "Bitcoin Hacked In 21 Seconds: Will It Happen In A Few Months? | Scott Stornetta"
date: 2026-12-18
category: Finance
excerpt: "**Cryptography veteran Scott Stornetta explains why AI and quantum computing have shrunk the migration deadline from years to months — and why Bitcoin may actually be better positioned than banks.**"
word_count: 2839
video_url: "GuKMKWMXvb4"
original_title: "Bitcoin Hacked In 21 Seconds: Will It Happen In A Few Months? | Scott Stornetta"
channel_name: "David Lin"
transcription_time: 0.0s
model: "unknown"
---
**Cryptography veteran Scott Stornetta explains why AI and quantum computing have shrunk the migration deadline from years to months — and why Bitcoin may actually be better positioned than banks.**

---

Whether cryptography is about to be broken by AI and quantum computing has moved from a theoretical debate to something sitting on the radar of governments, frontier labs, and financial institutions alike. Several Frontier Labs have already announced that theoretical and mathematical models could do the damage, news reports suggest quantum computing is advancing faster than expected, and joint statements from the biggest names in AI are now warning the public in plain language.

To make sense of it, David Lin welcomed back **Scott Stornetta**, CEO of **Sherlock** (Shermark), who has spent most of his professional career working on cryptography. Stornetta is also co-inventor, with Dr. Stuart Haber, of the digital notarization and data-integrity structures that underpin blockchain — work cited several times in the Satoshi white paper. (No, he is not Satoshi. He says so on the record, before anyone asks.)

## The Joint Warning: "The Weaknesses Have Always Existed"

The conversation began with a joint statement on recent advances in cryptography published by OpenAI and Anthropic. The key language:

> "In recent months, while testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed… We promptly reported these weaknesses to the US government and have been working closely with them since… The government referred to these discoveries in its December 2nd announcement."

The NSA issued a similar announcement and warning to the private sector, and Google and Microsoft published statements pointing in the same direction.

Stornetta's take on the phrase "have always existed" is that it can be read two ways — and both are true:

1. **The Platonic reading.** Mathematical truths don't change when someone discovers them. "Things that are true about mathematics were true before someone discovered them, and they continue to be true afterwards." It's like saying that if the Riemann hypothesis is true, the risk it posed always existed.
2. **The professional reading.** Researchers in the field have long known that some breakthrough could render a particular system less trustworthy and eventually obsolete.

He also notes the wording is deliberately constructive: these are *advances*, and the same skills that reveal weaknesses correlate strongly with the ability to design stronger ones.

## The Deadline Has Collapsed

So why is anyone sounding the alarm now?

"Because these recent advances are accelerating what people thought they would eventually need to do no matter what," Stornetta explains. The time frame has shrunk in some cases **from "we should deal with this in the next 5 to 10 years" to "in some instances we should deal with this in the next few months."** Averaged across all the various risks, he says, "it's more like we need to be working on this over the next year or so."

Is it happening today? "It is not happening today, that we know" — with the usual existential caveat.

## Encryption vs. Authentication: Two Different Clocks

For anyone without a technical background, Stornetta draws the most useful distinction of the interview: cryptographic protocols come in two broad branches.

- **Encryption protocols** exist to hide information from all but a privileged few.
- **Authentication protocols** exist to prove that something is genuine and untampered.

**Encryption is the nearer-term worry**, because of what's widely called **harvest now, decrypt later**: adversaries collect encrypted data today that they cannot read, store it, and decrypt it in, say, five years. If information is sensitive now and will still be sensitive in five years, Stornetta says, it's time to stop using the current encryption mechanism and switch to a more resistant one.

**Authentication carries a more relaxed time constraint.**

That distinction is where Bitcoin lands.

## Why Bitcoin May Have the Advantage Over Banks

"Bitcoin is an authentication and timestamp technology," Stornetta says, "and there's no secret, so to speak, that is being placed in a primary sense on the Bitcoin blockchain."

Because part of Bitcoin's strength is that the blockchain is a *public* record, harvest-now-decrypt-later is far less applicable to Bitcoin than to the many sensitive records held in banks.

"Many people's slant has been 'Bitcoin risky, traditional bank safe.' In fact it's a much more level playing field, with both needing to advance their technology — and in some instances, such as this one, Bitcoin actually has the advantage over traditional banking."

He's careful to say he isn't calling winners and losers, only trying to add balance and perspective to the recent news.

## "13 Quantum Computers Could Break a Bitcoin Key in 21 Seconds"

The headline-grabbing claim in the discussion: Google's reported finding that theoretically **13 quantum computers could break a Bitcoin key in 21 seconds**.

Stornetta calls it "a concern of a somewhat theoretical nature because of the wording: *a big enough computer*." He invokes Archimedes — "Give me a lever big enough and I will move the world" — and notes that we're still looking for that lever. Eventually, on the quantum side, we probably will have such machines. "But not today."

The vulnerability, as the reporting describes it, centers on the moment you send a payment: the transaction waits a few minutes before the network locks it in, creating a window in which a sufficiently powerful quantum machine could attack the exposed key.

### The Action Item for Individuals

Stornetta's advice is refreshingly concrete: **move your Bitcoin holdings to new, superior quantum-resistant keys.** "You can simply move it out of one wallet into a new one. I don't mean to make this sound simplistic, but it is as straightforward as that."

He adds that some adjustments will be needed in the Bitcoin infrastructure itself to make that fully copacetic. If someone feels extreme urgency, they could also temporarily move funds to another cryptocurrency that implements quantum resistance sooner, then move back to Bitcoin once convinced the necessary steps have been taken.

## What "Security Migration" Actually Means

The discussion also touched on a report that **Bitcoin Core developer Matt Corallo** wants to move away from relying solely on **SECP256K1** signatures by March 2027, saying he may sell Bitcoin held since 2011 unless security migration advances.

Stornetta breaks "migration" into two requirements:

1. **A decision on a more resistant signature scheme** — whether post-quantum or some other approach considered more resilient — must be agreed upon.
2. **Consensus must be reached** among effectively a majority of Bitcoin nodes that this is the agreed-upon direction.

"This is not the first time this has come up. Obviously SegWit was an example of something where the community was able to gain a consensus and make a transition. So there's precedent for it. No reason to think that a similar transition can't occur."

He also urges keeping Corallo's statements in balance: the same quote says the move is urgent *and* that he's confident it can be achieved in time. "It's an attention-grabbing line. It's an appropriate comment to make. But notice it's not 'the end of the world is coming.'"

## Is Bitcoin Still Worth Holding?

Pressed on the long-term case for holding an asset that could theoretically go to zero if keys are broken, Stornetta's first answer is: **compared to what?**

"If you say, 'Oh well, in a bank' — there was a recent Wall Street Journal editorial claiming that we now see Bitcoin was not digital gold but digital fool's gold. My response was simply: yes, but very few people hold gold in their basement. Instead they hold it with some other entity that gives them a record of their holding. And that is just as subject to potential for disruption, because those records are accessed and updated based on cryptographic codes and stored based on cryptographic codes."

He offers an analogy: put all your assets in grapefruit in a refrigerator and they're good for a few weeks, as long as you don't lose power. For any asset not directly under your physical control, "you have already crossed the cryptographic Rubicon."

Stornetta also shares his own heuristic for investors: he looks at markets. "Right now the market price for Bitcoin is $45,000. If it were indeed true that the risk is imminent and not theoretical, then the collective wisdom of the markets would make the price zero, not $45,000."

The takeaway: there is no existential threat *specific* to Bitcoin that isn't already implicit in any form of recordkeeping where your assets are held.

## Cryptographic Agility and the Double-Walled Gas Tank

If the original blockchain had one underappreciated advantage, Stornetta believes it was **cryptographic agility** — a concept built into the original blockchain papers and his and Haber's own system, but, "for mysterious reasons to me," never adopted by Satoshi.

He's careful not to overclaim: "I don't want to be caught on the side of *fundamentally unbreakable*. That's a very strong position to take." Satoshi's contribution, he says, was a brilliant tour de force built on a data-integrity model Haber and Stornetta had laid out a couple of decades before Bitcoin. Had the additional preventive mechanism been adopted, "there would be really no just a shrug at this point. Whereas now we need to actually take some action. This is not an 'I told you so' kind of thing. There's still plenty of time."

His best illustration of agility is not mathematical at all — it's a gas station.

When you bury a 10,000-gallon tank underground, contamination concerns require **double-walled tanks**, with a **sensor** in the space between the walls. When the inner wall corrodes and gasoline leaks into that gap, the sensor goes off: time to replace the tank. You swap it out, the soil is never contaminated, because you designed for the transition period where the first seal is broken but the second is not.

"That's the best cryptographically agile system — one that allows an orderly transition between the breaching of the first wall and the second, such that people can move on in an orderly fashion and never feel interrupted. What has happened is that the first wall has been broken in principle, so the sensors are going off loudly right now, because there's no second wall to hold things in. In principle there's still time to make the transition. It's just a little less elegant than the way we built the original blockchain, which in fact was a double-walled tank with a sensor in between."

Neither the vast majority of cryptocurrencies nor bank protocols were built with that agility in mind — only a theoretical acknowledgment that transitions would eventually be needed.

## The Risk That's Already Here: Deep Fakes

Asked how he knows he's speaking to a real human being, Stornetta admits the honest answer is continuity of video and audio across previous meetings — but that as deep-fake fidelity improves, "the gap between what can be synthesized and what is real or original is closing."

Then he plays Cassandra. **That time is already today.**

Just two months prior, it was disclosed that **Italy's largest bank — an Intesa Sanpaolo sub-institution — was hit by a highly sophisticated coordinated deep-fake campaign** across four different modalities. Not a low-level employee: the chairman and CEO of the branch, each impersonated to the satisfaction of the other, were faked. Over the course of a few days, **€95 million** was wired to the wrong place — and, to his knowledge, has not been recovered.

"In this case, the time is yesterday, if you want to contrast it with the soon-to-happen we've been talking about. There's no need to wait five years."

His conclusion: "Seeing is no longer believing. Hearing is no longer believing."

Asked whether he's withdrawing cash from banks, Stornetta says no — "and that's the short and simple of it."

## VPIN: A Virtual Private Identity Network

The natural follow-up is how to prevent such a heist. Stornetta points to the work he and Haber have now turned to full-time attention: secure identity assurance.

He starts with the original purpose of a VPN — not watching US Netflix from Europe, but placing software at both ends of a non-secure channel so that you have a "virtual," as-if-private physical connection to the other endpoint.

**VPIN** — virtual private identity network — applies the same architecture to identity. Software is locked down at both endpoints, binding identity to the credentials those endpoints hold, so you can know with certainty that the David Lin you're talking to today is the same David Lin you met face to face a year ago, and that a document presented for payment was authorized by that very same person. It echoes the blockchain's core strengths: decentralized, peer-to-peer, and publicly verifiable.

### Authorizing AI Agents

For a future where transactions are initiated by AI agents acting on your behalf, the answer is straightforward: **delegate authority.**

"The fundamental principle that identity binding rests on is effectively a vouching network. You prove who you are by showing who you know." Attacking such a system is harder than attacking Bitcoin — comparable in difficulty to a 51% attack — so an adversary will go look elsewhere for easier money.

Crucially, you can vouch for your agent, and that chain of authority can be traced publicly, so you know you're transacting with a legitimate delegation of authority from someone you trust.

Stornetta notes this isn't futuristic: "Even at this very moment, we're engaged in an agent-to-agent interaction. I have a real face and a real physical body, but there's an intermediation step done by very powerful processors that turns that into a digital signal, sends it over to you, and you have a similar agent on your end that decodes it and renders a representation of me. We're already in agent-to-agent commerce. It's just that these agents are going to have a little more flexibility and freedom to operate — and they can be similarly vouched for as any other credential."

## The Future Looks Bright — If You Move

Asked what a post-quantum world will look like for end users, Stornetta is unambiguous: **"It's going to be better. Way better."**

Security improves over time so long as two things happen: we make the transition now, and we trust that future systems build the double walls *before* the gas starts to leak.

Will the user experience become more cumbersome? "No. I think they can be made familiar, comfortable, easy to use. It's going to be a different world than the one we've lived in before, but this would not be the first time all of humankind has made a transition from one kind of world and traded it off for another that net-net they felt was worth moving to."

Pressed on whether society only acts after calamity strikes, he declines to predict the trigger — but points to the consensus in front of us.

"You should be moving sooner rather than later. That's the unified message from Google, Microsoft, the National Security Agency, OpenAI, Anthropic — and my tiny little personal word of advice. Surely all of those entities can't be involved in a vast conspiracy. Now is the time to be moving, and look forward to the future. It's going to be good."

---

## Summary

- **The deadline has collapsed.** Migration timelines once framed as "5 to 10 years" now stretch to "a few months" in some instances, and roughly a year on average across all risks.
- **Two clocks, two risks.** Encryption protocols face the nearer-term threat of *harvest now, decrypt later*; authentication protocols face a more relaxed timeline.
- **Bitcoin sits on the authentication side.** With no primary secret stored on-chain and a deliberately public ledger, harvest-now-decrypt-later applies far less to Bitcoin than to sensitive bank records — a more level playing field than most assume.
- **The 21-second claim is theoretical.** Google's report of 13 quantum computers breaking a Bitcoin key rests on the phrase "a big enough computer" — a lever we don't have yet.
- **Individual recourse is simple:** move holdings to new quantum-resistant keys, with infrastructure adjustments still required.
- **Network migration requires two things:** agreement on a more resistant signature scheme (moving beyond SECP256K1) and consensus among a majority of Bitcoin nodes — a precedent set by SegWit.
- **Agility is the real lesson.** The double-walled gas tank metaphor captures what Bitcoin's original design included and Satoshi didn't adopt: a sensor between the walls, allowing orderly transition before the first seal fully fails.
- **Identity fraud is already here.** A €95 million deep-fake heist at an Intesa Sanpaolo sub-institution shows that "seeing is no longer believing" is a present-tense problem, not a future one.
- **VPIN and delegated authority** offer a path to verifiable identity for humans and the AI agents acting on their behalf, built on a vouching network that is decentralized and publicly verifiable.

---
*Article generated using qwen4-35b-a3b-ud-q4_k_xl (asrock backend)*