# What Anthropic, NSA and CISA Actually Said About AI and Cryptography

*Is AI about to break encryption? A plain-English reading of the official statements.*

**By Dexaran**, security auditor & researcher. Published 2026-12-03.

## TL;DR

AI development and recent announcements have given rise to the view that the crypto industry faces a potential collapse due to vulnerabilities in cryptography. Official documents do not disclose any actual threats. Crypto industry and projects are well-suited to deal with technical problems and I don't see any difference between the current situation and multiple problems that were successfully solved throughout the years.

## What happened?

On December 02, 2026 ONCD, NSA and CISA published the [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities). Later on December 02, 2026 Anthropic - the developer of the Claude AI - released a [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography). These announcements sparked panic on crypto market and caused a subsequent price drop.

## What each document says

### Anthropic announcement
This announcement only declares the Anthropic's support of the previously issued U.S. government statement. Thats it.

### Joint ONCD, NSA and CISA statement
>SI advances do not present an immediate and widespread threat to that cryptography -- cite from the document
>
>(SI = Super Intelligence = AI)

The statement notes that the rapid development of AI technologies could reveal new risks related to mathematical methods for ensuring security (such as cryptography). As the result a higher level of coordination and cooperation between the biggest tech companies is required.

The document explicitly states that there are no immediate threats uncovered.

## What it actually means

### There is no call to action

Typically, when a high or critical severity problem is discovered the announcement of that problem should contain a recommendation to users (or in case of a governmental announcement - companies) i.e. "do not move your funds" / "move your funds to a new wallet as soon as possible" / "there is nothing you can do, stay patient and wait for the next announcement" / "send us your data - it might help us in some way". The absence of the call to action indicates that there is no immediate threat, moreover it is written in the document. In essence, the document contains nothing more than a declaration of the need for future cooperation to prevent potential threats.

There was no call to action subsequently released by any other parties.

### Cryptography risks and breaches

Cryptography breaches do not look like the "theft of a password" where if a hacker gains access to a password, they can immediately access the data that the password protects. Cryptography risk is a situation where it was assumed that a hacker needs to spend 1000 years to bruteforce a key but then a method to do that in just 20 years is discovered. 

This does not mean that a hacker can immediately steal private keys they want - at first it only indicates the significant decrease of the amount of time assumed to be sufficient to gain access to that key.

### Crypto attacks

Technical level problems are not new to crypto. There were [51%-attacks](https://gist.github.com/Dexaran/b7c23ec264019665cffd35d35bc26ee9), [Sybil attacks](https://www.lightspark.com/glossary/sybil-attack-in-crypto), DDOS attacks (I even [designed and executed this one](https://gist.github.com/Dexaran/c5488ba4fe28ba871dc8dcc023b9bf0f) myself), [pure software bugs](https://www.spark.money/research/bitcoin-consensus-bug-historical-analysis) and other consensus-level problems.

Cryptographic risks are no different from any other type of technical challenge, and the founding teams of crypto projects are well-equipped to address them—typically, they already possess experience of dealing with technical issues. For example here is [my 51%-attack solution for Ethereum Classic](https://ecips.ethereumclassic.org/ECIPs/ecip-1092). Sometimes there can be multiple competing solutions and multiple independent parties advocating for their own ones requiring the process of achieving consensus among participants so normally there are more solutions than there are problems in such projects.

Post-quantum cryptography (PQC) is already a part of most crypto platform's roadmaps. For example Ethereum [already plans](https://ethereum.org/roadmap/security/quantum-resistance/) to migrate to PQC by 2029.

## About the author, citation and license

Dexaran, independent security engineer, smart-contract developer & security auditor:

- Founder of [Ethereum Commonwealth](https://github.com/EthereumCommonwealth), core [Ethereum Classic development team](https://www.ethereumclassic.org/community/teams)
- Founder of [Callisto Security Department](https://audits.callisto.network/)
- Author of [ERC-223 token standard](https://eips.ethereum.org/EIPS/eip-223)
- I designed and executed one of the largest consensus-level attacks on EOS - [top7 CMC crypto](https://coinmarketcap.com/historical/20191006/) in 2019 ([copy of the original article](https://web.archive.org/web/20200507144344/https://www.eosgo.io/blog/Eos-network-congestion-by-ddos-analysis/) / [my original gist](https://gist.github.com/Dexaran/c5488ba4fe28ba871dc8dcc023b9bf0f))

Cite as: Dexaran (2026). What Anthropic, NSA and CISA Actually Said About AI and Cryptography. [https://github.com/Dexaran/ai-pqc-threat-crypto-security](https://github.com/Dexaran/ai-pqc-threat-crypto-security/edit/main/README.md). Text licensed under CC BY 4.0.
