---
title: The Largest Crypto Theft (my take)
slug: the-largest-crypto-theft
date: November 29, 2026
---

# The Largest Crypto Theft (my take)

*November 29, 2026*

In the 15th century, Gutenberg's movable type broke the scribes' monopoly on the written word. Five centuries later, TCP/IP did the same for information. In 2008, Satoshi Nakamoto published nine pages proposing the next step: if the internet democratized information, cryptography could democratize money.

On October 29, 2026, that promise took its biggest hit yet. And the hit didn't come from a break in the math.

## What happened

Blockchain intelligence firm TRM Labs traced about [$6.36 billion leaving Binance wallets across ten blockchains](https://www.securityweek.com/6-billion-binance-hack-bears-hallmarks-of-north-koreas-tradertraitor/), most of it in roughly 20 minutes. Binance itself put the figure at about [$6.3 billion](https://www.malwarebytes.com/blog/news/2026/10/binance-hit-by-largest-ever-crypto-theft-with-6-3-billion-stolen) and said it froze around $3 billion with help from blockchain partners. Totals are still moving, so treat every number here as a developing estimate.

Bitcoin and Ethereum were not broken. Binance's early investigation pointed to a compromised DevOps engineer's laptop as a possible entry point, used to reach a service container and submit unauthorized withdrawals. The company said it found no evidence that wallet private keys leaked. Its co-CEO told BleepingComputer this was not a simple one-click action by one engineer, and Binance said investigators had found additional breach points ([Malwarebytes](https://www.malwarebytes.com/blog/news/2026/10/binance-hit-by-largest-ever-crypto-theft-with-6-3-billion-stolen)).

TRM's reading is that the attacker gained the ability to make Binance's hot-wallet signing system sign transactions of the attacker's choosing, across chains, after at least a day and a half of preparation ([SecurityWeek](https://www.securityweek.com/6-billion-binance-hack-bears-hallmarks-of-north-koreas-tradertraitor/), [TRM](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history)).

## Who: TraderTraitor, the Lazarus-linked unit

The name comes from a 2022 joint advisory by the FBI, CISA and the U.S. Treasury. It describes a North Korean state-sponsored group that is [commonly tracked as Lazarus Group, APT38, BlueNoroff and Stardust Chollima](https://www.cisa.gov/sites/default/files/publications/AA22-108A-TraderTraitor-North_Korea_APT_Targets_Blockchain_Companies.pdf), targeting exchanges, DeFi protocols and crypto firms. Its intrusions typically begin with spearphishing aimed at employees, [often in system administration and DevOps roles](https://www.malwarebytes.com/ru/blog/social-engineering/2022/04/north-korean-lazarus-apt-group-targets-blockchain-tech-companies/).

The attribution for Binance came in layers:

- **Oct 30:** TRM Labs attributed the theft to TraderTraitor [with high confidence](https://www.ntd.com/blockchain-firms-link-north-korean-cyber-unit-to-6-3-billion-binance-hack_1182438.html). Chainalysis agreed and said it saw Binance proceeds [mixing with proceeds of the Bitget exploit from the previous month](https://www.securityweek.com/6-billion-binance-hack-bears-hallmarks-of-north-koreas-tradertraitor/).
- **Oct 31:** The FBI, with the Secret Service and IRS-CI, formally attributed the theft to North Korea's TraderTraitor and published [608 Ethereum, 19 Bitcoin and 1 Solana addresses](https://www.securityweek.com/fbi-flags-over-600-addresses-tied-to-north-koreas-binance-heist/), asking the industry to block them.

An attribution is a finding by investigators, not a court verdict. North Korea has [denied earlier hacking accusations](https://intokened.com/en/news/binance-hack-north-korea-tradertraitor-trm-chainalysis).

## This is a pattern, not a one-off

In February 2025, about [$1.4 to 1.5 billion in ETH was stolen from Bybit](https://techcrunch.com/2025/02/21/crypto-exchange-bybit-says-it-was-hacked-and-lost-around-1-4-billion), and the FBI named TraderTraitor five days later. The attacker [manipulated a transaction-signing process tied to a cold-wallet transfer](https://deepstrike.io/blog/Biggest-Crypto-Hacks-of-All-Time). Binance is the same story at roughly four times the scale.

TRM's 2026 Crypto Crime Report describes the shift: attackers have [moved up the stack](https://www.trmlabs.com/resources/blog/trms-new-crypto-crime-report-shows-illicit-flows-hit-a-record-usd-158b-in-2025), and infrastructure attacks on keys, wallets and access control now cause most losses, ahead of smart-contract exploits.

## Is it really "the largest"?

Among confirmed thefts, yes, by a wide margin. The one rival is LuBian's December 2020 case: an alleged theft of 127,426 BTC, [worth about $3.5 billion at the time](https://deepstrike.io/blog/Biggest-Crypto-Hacks-of-All-Time). It is disputed, and the "$14 billion" headlines come from valuing the coins at today's prices. So "largest" depends on the yardstick: confirmed, and measured at the time of theft.

## My take

Code can be trustless. The people who operate the keys cannot be. The most advanced attack on the most liquid exchange in the world didn't defeat cryptography. It went around it, through a laptop, a container and a signing pipeline. In practice, an engineer's workstation is the new vault door.

There is also an irony here. About $3 billion was frozen because issuers, networks and exchanges *can* freeze assets. The "permissionless" system was partly rescued by permissioned chokepoints, and U.S. prosecutors are [reportedly seeking forfeiture of more than $1.1 billion](https://tradersunion.com/news/cryptocurrency-news/show/4454992-bybit-hack-postmortem-security-risks) in frozen stablecoins. The moment crypto touches exchanges, banks and law enforcement, it lives under a social contract.

## What it means for everyday users

Binance has pledged to cover all losses from its reserves, so the direct exposure for ordinary customers is limited, though follow-on scams are common. Official guidance is to use Binance's own channels, never share authentication codes, and ignore "recovery" offers ([Malwarebytes](https://www.malwarebytes.com/blog/news/2026/10/binance-hit-by-largest-ever-crypto-theft-with-6-3-billion-stolen)).

The same social contract shows up at the retail level. In India, P2P sellers have had bank accounts frozen after unknowingly receiving proceeds of scams, and [Binance has acknowledged the risk in its own guidance](https://coinedition.com/binance-p2p-in-india-why-sellers-risk-bank-account-freezes/). That is a different crime from a state-backed heist, but the lesson is the same: the code may be final, but the world around it is not.

## What we still don't know

The full technical chain of the intrusion, the final loss figure, and how much will ultimately be recovered are all unsettled. I'll update this post as confirmed details are published.

## Sources

- TRM Labs, [North Korea Steals USD 6.36 Billion From Binance](https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history)
- SecurityWeek, [$6 Billion Binance Hack Bears Hallmarks of North Korea's TraderTraitor](https://www.securityweek.com/6-billion-binance-hack-bears-hallmarks-of-north-koreas-tradertraitor/)
- SecurityWeek, [FBI Flags Over 600 Addresses Tied to North Korea's Binance Heist](https://www.securityweek.com/fbi-flags-over-600-addresses-tied-to-north-koreas-binance-heist/)
- Malwarebytes, [Binance hit by largest-ever crypto theft](https://www.malwarebytes.com/blog/news/2026/10/binance-hit-by-largest-ever-crypto-theft-with-6-3-billion-stolen)
- CISA / FBI / Treasury, [AA22-108A: TraderTraitor](https://www.cisa.gov/sites/default/files/publications/AA22-108A-TraderTraitor-North_Korea_APT_Targets_Blockchain_Companies.pdf)
- TechCrunch, [Bybit hacked for around $1.4 billion](https://techcrunch.com/2025/02/21/crypto-exchange-bybit-says-it-was-hacked-and-lost-around-1-4-billion)
- DeepStrike, [Biggest Crypto Hacks of All Time](https://deepstrike.io/blog/Biggest-Crypto-Hacks-of-All-Time)
- TRM Labs, [2026 Crypto Crime Report highlights](https://www.trmlabs.com/resources/blog/trms-new-crypto-crime-report-shows-illicit-flows-hit-a-record-usd-158b-in-2025)
- Coin Edition, [Binance P2P in India: Why Sellers Risk Bank Account Freezes](https://coinedition.com/binance-p2p-in-india-why-sellers-risk-bank-account-freezes/)
- NTD, [Blockchain Firms Link North Korean Cyber Unit to $6.3 Billion Binance Hack](https://www.ntd.com/blockchain-firms-link-north-korean-cyber-unit-to-6-3-billion-binance-hack_1182438.html)
- Intokened, [Binance hack: TRM and Chainalysis blame North Korea](https://intokened.com/en/news/binance-hack-north-korea-tradertraitor-trm-chainalysis)
- Traders Union, [Bybit withholds full postmortem](https://tradersunion.com/news/cryptocurrency-news/show/4454992-bybit-hack-postmortem-security-risks)
- Malwarebytes (2022), [North Korean Lazarus APT group targets blockchain tech companies](https://www.malwarebytes.com/ru/blog/social-engineering/2022/04/north-korean-lazarus-apt-group-targets-blockchain-tech-companies/)

*Figures are as of November 29, 2026 and may change as investigations continue.*
