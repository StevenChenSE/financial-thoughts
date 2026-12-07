---
layout: post
title: "Critical Cyberattacks Warning: Why Governments Are Panicking | Sean Hackett"
date: 2026-12-07
category: Finance
excerpt: "In a matter of days, the cybersecurity world has been upended. The NSA issued an urgent call for immediate transition to post-quantum cryptography, eight of the largest technology companies on Earth j..."
word_count: 2318
video_url: "csf4KoJrFCM"
original_title: "Critical Cyberattacks Warning: Why Governments Are Panicking | Sean Hackett"
channel_name: "David Lin"
transcription_time: 0.0s
model: "unknown"
---
## A Perfect Storm of Threats Unfolds

In a matter of days, the cybersecurity world has been upended. The NSA issued an urgent call for immediate transition to post-quantum cryptography, eight of the largest technology companies on Earth jointly published an open letter urging accelerated action, and BTQ Technologies — a company that has been building quantum-resistant cryptographic hardware since long before the mainstream caught on — saw its shares surge 250% in a week.

The catalyst? Discoveries by frontier AI labs, particularly OpenAI and Anthropic, that artificial intelligence systems are posing novel cryptographic threats to the encryption standards that underpin virtually all of modern digital life — from online banking and email to government communications and cryptocurrency wallets.

Sean Hackett, head of silicon product at BTQ Technologies, who joined the discussion to explain the technical realities, put it bluntly: "Has it happened faster than you expected? 10,000%. This has happened way faster than I expected. A typical cryptographic migration takes 10 years. And for the long tail, it can take over 20 years."

## What Exactly Is Under Threat?

To understand the magnitude of the situation, it helps to understand how encryption works. Over the past 60 years, hundreds of cryptographic algorithms have been invented, but only a select handful have been chosen for standardization and mass deployment. These standards — RSA 2048, Elliptic Curve Cryptography (ECC), and others — are baked into nearly every device, library, and software package that performs an encryption function. They are the reason we can conduct business online, bank securely, and communicate privately.

The standardization process involves rigorous testing: experts attack these algorithms, and if no valid attack is found after extensive scrutiny, the algorithm is deemed secure enough for widespread deployment.

Now, AI is flipping that testing methodology on its head. Hackett identified three dangerous capabilities that frontier AI systems have demonstrated:

**1. AI is exceptionally good at discovering novel attacks.** It can search vast mathematical spaces far more effectively than human cryptographers alone.

**2. AI excels at optimization.** If an attack seems impractical today, AI can "hill climb" it — making something unfeasible into something practical in a remarkably short timeframe.

**3. AI is extremely good at conceiving new kinds of devices and computing approaches.** This mirrors the quantum computing threat, where entirely new types of hardware are being discovered continuously.

The combination means that an attack discovered today as merely theoretical could become practical within weeks, not years.

## The Timeline Is Collapsing

The traditional timeline for cryptographic migration was always measured in decades. The National Institute of Standards and Technology (NIST) released its post-quantum cryptography standards, and the expectation was that organizations had years — perhaps over a decade — to transition before quantum computers became "cryptographically relevant."

But the discoveries from Anthropic and OpenAI have compressed that timeline dramatically. Anthropic and the CIRG (a recently formed disclosure group) announced a novel attack on lattice encryption — a post-quantum encryption approach — that, while impractical today, could optimize rapidly with AI assistance. Meanwhile, intelligence agencies in the United States and the United Kingdom reacted by recommending decommissioning of some of the lesser-secured versions of existing algorithms, including low-bit-security ECC and RSA 2048, the standard that underpins a vast amount of internet communication.

The Financial Times reported that the breakthroughs from OpenAI and Anthropic actually triggered the NSA response, which in turn prompted the big tech open letter. The findings did not, as of the reporting, compromise RSA 2048 directly — but the threat was assessed as being on the verge of becoming critical, possibly within weeks or months.

Elon Musk responded to rumors of a frontier lab cracking RSA 2048 with a telling four-word tweet: "I've heard similar things."

## The Joint Statement: Eight Tech Giants Sound the Alarm

On December 2nd, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle published a joint statement titled "Joint statement on transition to post-quantum cryptography." The statement, which garnered 48 million views on X, read:

"We strongly support the guidance issued by the US government urging organizations to move to the algorithms in the National Institute of Standards and Technology postquantum cryptography standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet."

This is not a routine industry communiqué. When eight of the most powerful technology companies in human history jointly declare urgency, the message deserves attention.

## The "Patch Apocalypse" and Recent Cyber Attacks

The backdrop to this cryptographic crisis is a wave of cyber incidents that has already disrupted governments and institutions worldwide. The FAA grounded all flights after a critical piece of communications equipment required changes. The NSA itself was hacked. The US Air Force was breached. Canadian government websites went down. The UK pension site was taken offline. French bank Banco Popular suspended online operations after a cyber attack on December 1st.

Critically, Hackett argued that many of these outages were not the result of coordinated AI-driven swarm attacks by adversaries, but rather the consequence of what cybersecurity professionals call the "patch apocalypse" — the frantic, rushed application of security patches using AI tools, often without adequate testing time.

"We are a patch apocalypse and a math apocalypse happening at the same time at the moment," Hackett explained. "It causes people to make mistakes and to do things in a way that is very rushed."

The internet, he noted, is the most complicated system humanity has ever developed — millions of devices, millions of software packages, hundreds of thousands of companies. Making rapid changes to such a system without allowing time for careful testing inevitably produces outages and collateral damage.

The advice from intelligence agencies and cybersecurity experts is consistent: this is urgent, but it must be handled carefully. "Take the time. Do it right. Don't rush."

## Is Your Money Safe in the Bank?

For ordinary people, the most pressing question is personal: with all this turmoil, is my money safe?

Hackett's answer was measured but reassuring. Encryption, he noted, is actually one of the most tested and trusted technologies in cybersecurity. When security failures occur, they are typically not attacks on encryption itself, but on poor implementations of it — buggy software, unprotected systems, or human error.

Banks, he argued, are among the most incentivized organizations on Earth to maintain security. They face intense regulatory pressure, massive financial penalties for breaches, and spend enormous resources on cybersecurity. "I have to imagine that among all groups on the planet Earth, they're one of the groups that takes this the most seriously."

BTQ's own business reflects this reality: government, defense, banking, critical infrastructure, and blockchain are their primary clients. Banking sits right alongside government and defense in terms of the urgency and scale of investment.

However, Hackett also flagged a critical vulnerability: many organizations have hardware and infrastructure that literally cannot be fixed with a software patch. These systems — often decades old, embedded in critical infrastructure, defense equipment, or financial systems — would need to be physically replaced. And that "rip and replace" process is expensive, slow, and in some cases, potentially impossible to complete before a threat materializes.

## What About Bitcoin?

Bitcoin crashed 17% over the week, with most losses concentrated in the 48 hours following the NSA's guidance. The reason is specific: Bitcoin relies on ECDSA (Elliptic Curve Digital Signature Algorithm) with a particular non-standard curve chosen by its anonymous creator, Satoshi Nakamoto. This is exactly the type of encryption that quantum computers were always expected to break — and now there is speculation that AI-driven attacks may threaten it sooner.

Interestingly, this vulnerability was acknowledged at the very beginning of Bitcoin's existence. The original Satoshi Nakamoto forum post discussed the possibility of the underlying cryptography being broken and what it would take to fix the problem. But Bitcoin's governance structure — maintained by a small network of core developers with a community historically resistant to change — makes rapid protocol upgrades extremely difficult.

"There's no direct evidence showing a break that is practical today on the encryption," Hackett clarified. "It's just we don't know what the long-term security of it is going to be."

Even hardware wallets offer no protection if the underlying encryption can be broken. "If it's using encryption that could be broken, then a hardware wallet can't stop that type of attack," Hackett confirmed.

On the other hand, the Ethereum Foundation has been taking the problem very seriously, developing its own post-quantum cryptographic algorithms and protocols. Hackett praised the blockchain community's cryptographic work: "It's honestly building like a new internet on hard mode. The fact that it still manages to exist and protect things and remain largely secure is nothing short of a miracle in my opinion."

BTQ has also contributed to this space with Bitcoin Quantum, a project led by Chris Tam that builds a post-quantum version of Bitcoin, designed 100% with post-quantum cryptography from the ground up.

## BTQ Technologies: The Company at the Center of the Storm

BTQ Technologies' stock surged from an intraday low of $1 on November 25th to $353 on December 3rd, bringing its market capitalization to approximately $411 million. The rally reflects both the urgency of the threat and the market's recognition that BTQ has been building the exact technology needed for years.

The company's core innovation is the QCIM (Quantum Cryptographic Engine IP Module) — a new kind of circuit architecture that can run new encryption schemes whenever they are developed, on silicon that is both secure and performant. This addresses what Hackett called the fundamental problem with current hardware: most chips bake in a single encryption algorithm, and when that algorithm needs to change, the entire device must be replaced.

"Think of it as a long-term hedge," Hackett explained. "If AI or quantum or a combination of these technologies ends up making it so that what we thought was secure in the encryption world is truly not, and you have to invent new schemes, you won't have to rip and replace again."

A colleague's phrase captured the philosophy perfectly: "Don't make Q-Day Groundhog Day."

BTQ operates on two fronts. On the defensive side, it provides crypto-agile hardware and a trusted vendor network to help organizations migrate. On the offensive side, its quantum computing research team continuously assesses new quantum algorithms to understand how quickly quantum threats might materialize.

The company has been in beta for its QCIM architecture since late August, expects to finish development in Q1 of the coming year, and targets production-grade tapeouts by 2027.

## The Migration Path: What Organizations Need to Do Now

For organizations — whether banks, governments, or enterprises — Hackett outlined a clear starting point: inventory. Catalog every piece of equipment, every electronic device, every software system. Determine what cryptography each uses, whether it can be patched, and whether it needs replacement.

Some researchers believe that organizations that haven't started this inventory process are "almost beyond the point of no return."

From there, the action plan involves:

- **Hardware first.** Major hardware upgrades are the most difficult, expensive, and time-consuming element. Start purchasing now so equipment is available if threats accelerate.
- **Software patching.** Many interim systems can be addressed through software updates from vendors. But organizations must pressure their software providers — especially those using open-source dependencies — to update their cryptography quickly.
- **Vendor accountability.** If a software vendor won't commit to updating encryption, that's a signal to find a different partner. The hidden cost of the migration is often the willingness of the software ecosystem to move fast enough.
- **Crypto-agility as insurance.** The scariest scenario isn't just that today's encryption gets broken — it's that the replacement encryption might also prove insecure in the future. Organizations need systems that can adapt to new algorithms without another massive infrastructure overhaul.

## A Warning Against Panic

Throughout the conversation, Hackett repeatedly cautioned against letting fear and rumor drive decisions. The rumor mill around whether RSA 2048 has already been broken, whether ECC was always compromised, whether nation-states have planted backdoors — these are serious questions, but they remain unverified.

"We don't exactly know what the findings have been," he stated. "We have as much evidence as everybody else does."

He drew an analogy to high-profile court cases: "Do you jump on Twitter and immediately start taking someone's side, or do you review the evidence and wait?"

The responsible path, according to Hackett and the broader community, is to treat the threat as real and urgent while avoiding the spread of unverified claims that could cause unnecessary panic or, worse, complacency.

## The People Who Saw This Coming

Perhaps the most striking aspect of this moment is that the people best positioned to solve it have been warning about it for years. Hackett founded Radical Semiconductor out of Stanford as one of the very first teams to attempt building post-quantum secure hardware — even before NIST released its post-quantum standards. He has been advocating for cryptographic migration since 2021.

"If Q-Day ended up becoming AI Day nine years early, then it would be the people who have invested in this way before anyone thought it was cool or interesting or useful that are going to reap the rewards," he said.

The NSA, NIST, intelligence agencies, frontier AI labs, and companies like BTQ are all operating with the same understanding: the timeline has collapsed, the threat is real, and the window for careful, deliberate action is narrowing fast.

The question now is not whether the cryptographic migration will happen. It's whether it will happen fast enough — and whether the organizations responsible for protecting our digital infrastructure have the foresight, resources, and willingness to act before the math apocalypse arrives.

---
*Article generated using qwen4-35b-a3b-w4a16 (asrock backend)*