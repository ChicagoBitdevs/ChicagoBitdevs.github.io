---
layout: post
type: socratic
title: "Socratic Seminar 84"
---

## Announcements

Please join us for our next Socratic Seminar! A special thanks to Strike for the event space.

Doors open at 6pm with discussion starting shortly after!

[Follow ChiBitDevs on twitter](https://x.com/chibitdevs)

## CBC/F&C events

<https://www.chicagobitcoincollective.com/>  

## Vulnerabilities

### Bitcoin Core: node stall through duplicate orphan announcements (CVE-2026-117348)

**Upgrade to Bitcoin Core 30.5, 31.3, or 32.1. Versions 29.0 to 31.2 are affected, and 29.x is end of life.**

A peer could send one inv message repeating the same orphan wtxid 50,000 times and stall block and transaction processing for over 12 seconds per message. Rated medium severity.

<https://bitcoincore.org/en/2026/11/20/disclose-orphan-inv-stall/>  

### Electrum: CVE-2026-117601 exploited by 70+ malicious servers

**Upgrade to Electrum 4.8.3 or later. Versions 4.3.4 through 4.7.2 are affected.**

A malicious server can replace a just-broadcast transaction with one paying the attacker, then trick the user into fee-bumping it with RBF. Since mid-November more than 70 malicious servers have been running the attack, and at least one user has lost funds.

<https://github.com/spesmilo/electrum/security/advisories/GHSA-6jp4-8v48-cc5v>  
<https://bnoc.xyz/t/electrum-proxy-servers-spun-up-in-mid-november-2026/215>  
<https://x.com/0xB10C/status/2125363689750757396>  

### Chainflip vault exploit: 133 BTC and ~$12.6M taken

An attacker used a bug in a p2p networking library to pull key shares from Chainflip's validators and drain its vaults.

<https://chainflip.io/blog/incident-report-vault-exploit-21-november-2026-part-1>  
<https://x.com/gringokiwi/status/2124916316679078031>  
<https://x.com/Chainflip/status/2124221824116703335>  

### #FREESAMOURAI prize draw LND node drained

An attacker closed the charity draw's Lightning channels and swept the funds from its LND node.

<https://x.com/RMessitt/status/2123150588800070102>  

### Optimizely supply chain attack served a crypto clipper on 178 sites

Malicious JavaScript injected through Optimizely swapped wallet addresses on 178 sites, including Ledger and Zoom.

<https://blog.report-uri.com/worlds-largest-brands-infected-with-malware-via-optimizely/>  

### nginx2root: pre-auth RCE in nginx's default HTTP/2 config

Five CVEs give pre-auth RCE on nginx 1.9.5 through 1.31.8 and are fixed in 1.31.9.

<http://nginx2root.com>  
<https://x.com/BtcpayServer/status/2123106381729591461>  

### Java4Shell (CVE-2026-114938): RCE in OpenJDK's Base64 decoder

A Base64 decoder bug on AVX-512 CPUs gives pre-auth RCE on Jira, Jenkins, and others, and Oracle patched it on Nov 17.

<https://calif.io/java4shell>  

### Hijacked ad tag on Dutch sites targeted older iPhones

A modified ad tag on at least 12 Dutch sites served an exploit for older iPhones that could expose wallet keys.

<https://x.com/TFTC21/status/2122263773255770489>  

### Luxor Commander compromised, 64k miners redirected to OCEAN

Attackers hijacked Luxor's Commander software and pointed about 13 EH/s at OCEAN for two hours.

<https://x.com/hash_bender/status/2122016210628096216>  
<https://x.com/hash_bender/status/2122028102150983770>  
<https://x.com/mononautical/status/2121923460016607492>  

### eMudhra revokes 8 more CAs, 16 total

eMudhra revoked 8 more intermediate CAs because it can't show their keys were handled per its policy.

<https://thehackernews.com/2026/11/emudhra-revokes-8-more-cas-it.html>  

### Trezor shipping partner Skladon breach

An attacker exported names, addresses, and contact details for about 27,000 Trezor orders placed Aug 9 to Nov 7.

<https://trezor.io/blog/news/data-breach-at-trezor-shipping-partner-skladon>  

## NSA advisory: AI labs disclosed classical attacks on 256-bit ECC

On Dec 1 and 2 the NSA, CISA, and ONCD said US AI companies privately disclosed results affecting elliptic curves including P-256 and Curve25519. NSA told operators to move to ML-KEM and ML-DSA, using P-384, P-521, or RSA-3072 in the meantime. secp256k1 was not named, but it is also a 256-bit curve.

<https://words.filippo.io/nsa-advisory/>  
<https://x.com/LLFOURN/status/2128278144989954480>  

## Design for a Bitcoin cryptography upgrade

Nine Bitcoin Core contributors said post-quantum signatures are now their top priority, with draft BIPs targeted for the end of January 2027. Their design is a P2MR-style output with a required SHRINCS hash-based leaf (548 to 5,777 byte signatures) and an optional P-521 leaf that a NUMS-point tripwire can disable.

<https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338>  
<https://x.com/darosior/status/2128599016791261399>  
<https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/7>  
<https://x.com/Rob1Ham/status/2130338424766759317>  

## The P-521 choice and bigger-curve alternatives

P-521's published parameters check out and its seed origin was solved in October, but its base point is still unexplained. The Philly BitDevs brief finds that a 512-bit version of y² = x³ + 7 is either weak or worse than P-521. Others propose a bigger curve in a hybrid, or a 384-bit port of libsecp256k1.

<https://bitdevs.magicinternetmath.com/content/p521>  
<https://x.com/roasbeef/status/2129385299277119583>  
<https://github.com/callebtc/secp384k1>  

## First Lightning channel with post-quantum signatures

A test channel on SHRINCSnet uses SHRINCS over P2MR for commitments, HTLCs, and revocations. A force close and a breach penalty have both confirmed on chain.

<https://x.com/evankaloudis/status/2130758180644995456>  

## Espresso PQSB: quantum-safe spends without a soft fork

Practical Quantum Safe Bitcoin uses OP_CODESEPARATOR and precommitted signatures to make spends quantum-safe under today's rules. The SegWit variant relays as standard P2WSH. Mainnet spends have confirmed at 80 to 91 bits of forgery security.

<https://medium.com/@espressosys/the-first-practical-path-to-quantum-safe-bitcoin-1b07632c5bbc>  
<https://x.com/mononautical/status/2128118849371603430>  
<https://x.com/mononautical/status/2128151319643041799>  
<https://x.com/mononautical/status/2129419047632834715>  

## Binance moves its cold wallet to fresh addresses

Binance is moving about 255k BTC off its heavily reused cold wallet address to fresh P2WSH addresses as a quantum precaution. It also committed $10M to post-quantum work.

<https://x.com/binance/status/2129417642910142687>  
<https://x.com/mononautical/status/2129588946925666453>  

## 2009 block rewards moving

Since Dec 2, 223 untouched P2PK block rewards from blocks 28704 to 32487 (11,150 BTC) have moved to fresh addresses. Nonce patterns point to early miner ArtForz rather than Satoshi, even where blocks overlap Patoshi ranges.

<https://x.com/MrHodl/status/2129932636059574755>  
<https://x.com/mononautical/status/2129165854734700623>  
<https://x.com/mononautical/status/2129984985419645411>  

## Debate over freezing Satoshi's coins

Allen Farrington argues a freeze soft fork can't be tested in advance, and that a quantum attacker could bribe miners with the stolen coins to break it. Lyn Alden makes the case against freezing on property and precedent grounds.

<https://x.com/allenf32/status/2129987712287735947>  
<https://x.com/LynAldenContact/status/2128654530292154746>  

## BN254 declared insecure

The Ethereum Foundation said the BN254 pairing curve, used by Tornado Cash and many ZK systems, should be treated as insecure against classical attackers. secp256k1 does not have the pairing property, so it is not affected.

<https://blog.ethereum.org/2026/12/06/bn254-security-warning>  
<https://x.com/Rob1Ham/status/2129605348537319931>  

## Testnet5 launched with P2Pool v2

Testnet5's genesis block was mined publicly after mainnet block 975,744. It has no difficulty exception, enforces BIP54 from block 1, and has a P2Pool v2 deployment running.

<https://x.com/stevenroose3/status/2121490980671021286>  
<https://x.com/murchandamus/status/2121404288241148349>  
<https://x.com/btcinsider__/status/2124160672057462857>  

## Stratum V1 hashrate hijacked at 1,000+ mining sites

Braiins counted 24 incidents from Nov 7 to Nov 20 in which BGP route hijacks redirected plain Stratum V1 connections to an imposter pool, with affected hashrate up to 1.9 EH/s. Miners should switch to Stratum V2, or to V1 over TLS with firmware that checks the pool's certificate.

<https://braiins.com/blog/bitcoin-hashrate-hijacking-unencrypted-stratum-v1>  

## Braiins FPPS pool mines non-bitcoin chains with miner hashrate

Over a 21-hour test, 1,242 of 6,674 jobs (about 18% of hashrate) from Braiins FPPS pool were for Bitcoin Cash, eCash, Qbit, and DigiByte.

<https://osmu.xyz/t/non-bitcoin-mining-on-braiins-fpps-pool/125>  

## Draft BIPs for anti-exfil signing

Connor Avila proposed two draft BIPs for a two-round anti-exfil protocol for Schnorr and ECDSA, where the host adds randomness to the signer's nonce. They come with test vectors, a Python reference, and libsecp256k1 modules.

<https://bitcoinops.org/en/newsletters/2026/11/13/#draft-bips-for-anti-exfil-signing>  

## Praxis: practical witness encryption for NP

Praxis gets witness encryption down to under 8 GB ciphertexts, with encryption and decryption in seconds at 100-bit security. The authors' goal is proof verification on Bitcoin without challengers or operators.

<https://eprint.iacr.org/2026/2971>  
<https://x.com/dntse/status/2124858372386337089>  
<https://x.com/ercwl/status/2126693411314966800>  

## Liquid: stolen BTC moving, L-BTC supply falls

The 598.5 BTC still held from September's Liquid exploit moved for the first time. Large peg-outs cut L-BTC supply from a peak of 4,266 to 2,442 BTC.

<https://x.com/mononautical/status/2126714551546806595>  
<https://x.com/mononautical/status/2127201628784853101>  

## Binance hack freezing order served by dust

Gibson Dunn won a $6.5B worldwide freezing order from the Abu Dhabi Global Market Courts over the October Binance hack. It served the order by dusting about 23,500 bitcoin addresses.

<https://x.com/mononautical/status/2127655903256248499>  

## Liana defaults to Taproot

New Liana wallets use Taproot, so a single-key primary path spends through the key path. Spends no longer reveal the recovery key or timelock.

<https://x.com/lianabitcoin/status/2124907874144997534>  

## Second's Swaptopia

Swaptopia does on-chain to Lightning swaps in the browser through Second's Ark server, with keys kept in a browser wallet.

<https://labs.second.tech/swaptopia>  

## Bark 0.8.1

Bark 0.8.1 lets users fully presign emergency exits, including CPFPs, so a third party can broadcast them while the wallet is offline.

<https://x.com/secondhq/status/2120890608374120543>  

## Haller-1: handwritten seed OCR on SeedSigner

Haller-1 is a set of small open-source models (714k parameters) that read handwritten BIP39 words offline on a Raspberry Pi Zero in under 10 seconds. The SeedSigner integration is a proof of concept.

<https://github.com/haller-project/haller>  

## On-chain oddities

Someone is spending P2PK and P2PKH outputs using the SIGHASH_SINGLE bug to make short signatures for made-up pubkeys. Elsewhere, someone embedded a fake PSBT claiming to sweep Satoshi's block 1 reward, and a vibe-coded wallet sent 1 BTC to an anyone-can-spend output.

<https://x.com/mononautical/status/2121503248263823682>  
<https://x.com/mononautical/status/2121827849917317550>  
<https://x.com/mononautical/status/2122867360814243885>  
<https://x.com/mononautical/status/2130181846663413892>  
<https://x.com/mononautical/status/2123610848807801027>  

## Digital Panopticon News

### Google Play to publish developers' home addresses

From March 1, 2027, Google will show the home address and phone number of developers who earn regular money from their apps to users worldwide. PO boxes are not accepted.

<https://x.com/Pirat_Nation/status/2126286163266736368>  

### Mexico's "anti-meme law" takes effect

The law carries up to 5 years in prison and $63.1K fines, and critics say its broad wording could cover satire.

<https://x.com/LatamData/status/2122086742060929373>  

### France proposes a registry of self-custody wallets

A French finance committee proposes a registry of self-custodial wallets holding over €5,000 and a presumption of money laundering for no-KYC platforms. It called data leaks "the only relevant objection" and still backed the plan.

<https://www.therage.co/france-proposes-to-build-registry-of-all-cryptocurrency-users/>  

### France asks telecoms to DNS-block social media

The French Prime Minister asked telecoms to DNS-block social media ahead of protests.

<https://www.article19.org/resources/france-dns-blocking-proposal-poses-a-threat-to-free-expression/>  
<https://x.com/NeerajKA/status/2123121942928453898>  
