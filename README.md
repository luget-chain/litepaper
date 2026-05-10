# LUGET

## Sound Money. Safe Programmability. One Chain. No Insiders.

### Litepaper — Version 0.1.0

**Author:** Kipngetich Clinton
**Location:** Waigeri, Bomet County, Kenya

---

## Abstract

Money on the internet should be both sound and useful. It should hold value across generations and move freely through applications. Yet every blockchain forces a choice: hard money that sits inert, or programmable assets that inherit the risks of every contract they touch.

This is not a tradeoff we accept in the physical world. Gold in a vault does not become less valuable because a bank upstairs made a bad loan. The two domains are architecturally separate, legally firewalled, and secured by different institutions. The internet's financial infrastructure deserves the same design.

LUGET is a dual-domain Layer-1 blockchain built on a single principle: monetary integrity and programmability must be architecturally separated, not merged into a single fault domain. The protocol consists of a UTXO Core for sound money and an object-centric Virtual Machine for safe applications. They are connected by a cryptographically firewalled bridge. They are secured by a single validator set with partitioned economics. A failure in one domain cannot contaminate the other.

The Core enforces an asymptotic hard cap of 100 million LGT with a protocol-level deflationary floor. The VM replaces shared ledgers with a physical-property model: assets are objects you hold, not balances in someone else's contract. Types declare capabilities at creation, making vulnerabilities like re-entrancy and approval abuse structurally impossible. Parallel execution is the default, not an optimization. The bridge enforces a one-way cryptographic airlock with independent attestation and a guaranteed escape path if the VM ever fails.

Security is funded through dual revenue pools—a stable monetary tithe for Core, a dynamic fee market for the VM—linked by a single uptime requirement. Validators who fail either duty lose both incomes. Slashing burns stake, turning every slashable offense into a deflationary event.

Governance fractures power across four independent institutions. No single body can alter monetary policy, modify the bridge, or change the constitutional rules without near-unanimous consent of the active stakeholders, enforced by multi-month timelocks.

LUGET enters the world with no premine, no venture allocation, and no insider tokens. One hundred percent of supply is earned through mining, staking, building, and importing capital—the four forms of work that make a blockchain valuable.

This paper presents the architecture that makes this possible. A blockchain can be sound money. A blockchain can be a safe application platform. LUGET is the proof that it can be both—without compromise to either.

---

## 1. The False Choice

### 1.1 Two Ledgers, One Tradeoff

Every blockchain today asks its users to make the same decision: do you want your assets to be sound, or do you want them to be useful?

If you choose soundness, you hold an asset on a chain designed for monetary integrity. Transactions are simple. The supply is predictable. The attack surface is minimal. But the asset sits idle. It cannot participate in lending markets, decentralized exchanges, or programmable agreements without first being handed to a custodian or wrapped into a different chain—at which point it is no longer sound. It is now only as secure as the bridge, the custodian, or the smart contract that holds it.

If you choose utility, you move your assets onto a programmable chain. Suddenly your money can do things: earn yield, serve as collateral, govern protocols, represent ownership. But it now lives in a shared computing environment alongside millions of lines of smart contract code. A bug in an unrelated application can freeze your funds. A governance attack on a protocol you have never used can devalue the collateral backing your loan. The monetary integrity of your asset is now inseparable from the correctness of every contract in the system.

This is the false choice. It is presented as a law of nature. It is not.

### 1.2 What the Physical World Already Solved

Consider a gold vault in a commercial bank.

The gold sits in a secured, audited, physically isolated storage facility. Its purity is assayed. Its weight is verified. Its existence is independent of everything else the bank does.

Upstairs, the same bank runs a lending desk. It issues loans. It trades derivatives. It takes risks. Some of those risks go bad.

If the lending desk makes a catastrophic error—if it writes loans that all default simultaneously—the bank may fail. Shareholders lose their equity. Bondholders take a haircut. The building may be sold to a new owner.

But the gold in the vault is not the bank's asset. It is the depositor's property, held in custody, legally and physically separated from the bank's own balance sheet. The bank's failure does not make the gold vanish. The gold's soundness was never contingent on the bank's prudence.

This separation is not a technical accident. It is a legal architecture refined over centuries. The vault and the lending desk share a building, a brand, and a security guard. They do not share a fault domain.

### 1.3 What the Internet Got Wrong

When blockchain architects designed the first programmable chains, they made a foundational choice that the physical world rejected long ago: they merged the vault and the lending desk into a single fault domain.

In the dominant account model, there is no architectural distinction between a user holding the native asset and a DeFi protocol managing billions in deposits. Both are entries in the same global state. Both are modified by the same execution engine. Both are only as secure as the most complex, least-audited contract that shares the same state.

This is why a single re-entrancy bug can drain a contract that held user deposits for years. Why a governance attack on one protocol can cascade through composable DeFi and affect assets that never opted into that protocol. Why a smart contract wallet with a bug can lose funds that were stored in it, as though a faulty safe could retroactively erase the gold that was placed inside it.

The shared execution environment is the single point of failure for all programmable value. Users accept this because they have been told there is no alternative—that a programmable blockchain cannot also have firewalled custody.

This is not true.

### 1.4 The Two-Domain Principle

The insight that drives LUGET is deceptively simple:

> A blockchain's monetary base and its application layer should be architecturally separate domains, secured by the same validator set but incapable of contaminating each other.

This is not a bridge between two chains. It is a single protocol with two execution environments, connected by a cryptographically firewalled airlock that enforces three invariants:

1. Value can enter the application domain only by provably locking it in the monetary domain. No application can create the base asset out of thin air.
2. Value can exit the application domain only after a mandatory delay with independent verification. No application bug can trigger an unauthorized withdrawal.
3. If the application domain fails permanently, every depositor can unilaterally reclaim their assets on the monetary domain. No application failure can trap capital indefinitely.

These three invariants mean that a user holding LGT on the LUGET Core has the same assurance as a gold depositor in a physical vault. What happens in the VM—the lending desk upstairs—can affect the VM's economy. It can affect the VM's reputation. It can affect the VM's future. But it cannot reach down and alter the Core ledger. It cannot print LGT. It cannot destroy LGT. It cannot prevent a depositor from eventually reclaiming their locked assets.

### 1.5 The End of the False Choice

LUGET does not ask users to choose between sound money and useful applications. It gives them both, separated by the same architectural principle that protects physical assets: custody is not execution, and a vault is not a trading floor.

The rest of this paper describes how this principle is implemented—the object model that makes applications safer, the bridge that makes the separation enforceable, the economics that make the system self-sustaining, and the distribution that ensures no insider begins with an advantage.

But the foundation is this: the false choice was always a design failure, not a technical necessity. Correcting it is the reason LUGET exists.

---

## 2. How LUGET Works

### 2.1 Two Domains, One Chain

LUGET consists of two execution environments running under a single consensus mechanism. They share a validator set, a native asset, and a block production schedule. They do not share state.

|  | **LUGET Core** | **LUGET VM** |
| :--- | :--- | :--- |
| **Purpose** | Sound money | Safe applications |
| **Data model** | UTXO (like physical cash) | Objects (like physical property) |
| **What you hold** | LGT coins | Tokens, NFTs, contracts, assets |
| **Security model** | Stateless verification | Type-level safety guarantees |
| **Failure domain** | Self-contained | Self-contained |
| **If it breaks** | VM unaffected | Core unaffected |

The separation is not cosmetic. It is enforced by the protocol at the lowest level. A validator running LUGET operates two state machines simultaneously. Neither can read or write to the other's memory. The only path between them is the bridge.

### 2.2 The LUGET Core: Digital Gold That Stays Gold

The Core is designed to do one thing and do it permanently: track who holds how much LGT, and ensure that the rules governing LGT never change without extreme consensus.

**UTXO Model**

Like physical cash, LGT exists as discrete pieces—Unspent Transaction Outputs—each with a specific amount and an owner. When Alice sends 50 LGT to Bob, she does not update a shared database. She consumes one of her UTXOs and creates a new one owned by Bob. Verification is local and stateless: a node can validate Alice's transaction by checking only her UTXO and her signature, without knowing the rest of the chain's state.

This is the model that has secured over a trillion dollars of value. It is simple enough to verify on a phone. It is the foundation of LUGET's monetary integrity.

**Fixed Supply with a Floor**

The maximum supply of LGT is 100 million. It approaches this cap asymptotically over decades through a decaying inflation schedule. Transaction fees are partially burned, removing LGT from circulation. If burns would push the effective issuance below 0.5% annually, the protocol automatically reduces the burn rate—ensuring LGT never becomes purely deflationary, which would destroy its utility as a medium of exchange. The supply is finite. The floor is permanent.

**What Core Cannot Do**

Core has no smart contracts. No virtual machine. No programmability beyond the simple scripts that lock and unlock UTXOs. This is a feature. The attack surface is so small it can be formally verified. Core does one thing, and its simplicity is its security.

### 2.3 The LUGET VM: Property, Not Database Entries

If Core is the vault, the VM is the entire economy built on top of it. But unlike existing programmable blockchains, the VM does not store your assets in a shared ledger controlled by contracts. It stores them as objects you own directly.

**Objects, Not Balances**

In a traditional smart contract platform, your USDC lives inside the USDC contract as a database entry. To send it, you ask the contract for permission. The contract must include an approve function, a transferFrom function, and security checks that the developer must remember to write correctly. If they forget, your funds are vulnerable.

In the LUGET VM, a token is an object. It has an ID. It has a type. It has an owner. It lives in your account, not in a contract. Sending it to Bob moves the object itself, the way you would hand over a physical coin. No contract holds it. No approval is needed. The ownership change is a native operation of the runtime, not a function call that a developer might get wrong.

**Types That Prevent Bugs**

Every object has a Type, and every Type declares four abilities at creation:

| Ability | If present | If absent |
| :--- | :--- | :--- |
| **Copy** | Object can be duplicated (for receipts, tickets) | Object is unique (for money, NFTs) |
| **Drop** | Object can be deleted casually | Object must be explicitly consumed |
| **Store** | Object can be placed inside another object | Object remains independent |
| **Key** | Object has a global ID and can be owned | Object is temporary |

A Coin Type declares Key and Store. It explicitly does not declare Copy or Drop. This means you cannot duplicate money—the runtime rejects it. You cannot accidentally delete money—the runtime rejects it. These are not warnings or best practices. They are enforced at the bytecode level.

**Parallel Execution**

Because objects are independent and ownership is explicit, the VM can determine which transactions conflict before executing them. If Alice sends an NFT to Bob and Charlie sends LGT to Dave, these transactions touch different objects. The VM executes them simultaneously across multiple processor cores. The result is deterministic, but the path is parallel—delivering throughput that sequential execution cannot match.

### 2.4 The Firewalled Bridge: The Airlock Between Domains

The bridge is not a third-party application. It is a protocol primitive that connects Core and VM under the same validator set, enforcing the separation that makes the entire architecture coherent.

**Deposit: Core to VM**

1. Alice creates a special UTXO on Core called a CLock (Collateralized Lock). Her LGT is now frozen.
2. The Core block header commits to the CLock's existence in a cryptographic proof.
3. A committee of 100 randomly selected, independent light clients verifies this proof and produces a threshold signature attesting to it.
4. The VM's built-in Bridge Module verifies the attestation and, if valid, mints a Coin<LGT> object owned by Alice.

The LGT has moved from a frozen UTXO to a living object. It can now be used in any application inside the VM.

**Withdrawal: VM to Core**

1. Alice sends her Coin<LGT> object to the Bridge Module's withdraw function. The object is destroyed.
2. At the end of the epoch, the VM validators produce a final state root that records the destruction.
3. This state root is committed to the Core chain. A mandatory delay of one epoch (approximately 12 minutes) follows.
4. After the delay, Alice submits a cryptographic proof to Core showing that her withdrawal was recorded in a finalized epoch. Core validators verify the proof against the state root already inscribed in their own history.
5. If valid, the CLock is destroyed and a standard UTXO containing Alice's LGT is created on Core.

The withdrawal is not authorized by the VM. It is verified by Core independently.

**The Escape Hatch**

If the VM suffers a catastrophic liveness failure—if it stops producing epochs entirely—the bridge includes a unilateral close path. After a predefined number of blocks without a VM state root commitment, Alice can sign a transaction on Core that spends her CLock directly back to herself. No VM proof required. The escape hatch is built into the CLock's UTXO script at the protocol level. Capital cannot be trapped.

**The Managed Pause**

If the VM exhibits a recoverable failure, the Core Council can trigger a Managed Pause. This freezes the unilateral close countdown for a maximum of 14 days, giving developers time to patch the issue. The pause cannot be renewed without LGT holder ratification. It is a pressure-release valve, not a backdoor.

### 2.5 The Complete Picture

A single validator set secures both domains. A single asset powers both economies. A single bridge connects them with cryptographic guarantees. A failure in either domain stays in that domain.

---

## 3. The Object Model: Why Owning Matters

### 3.1 Two Ways to Think About Assets

There are only two ways to represent ownership in a digital system.

**The Spreadsheet Model.** Somewhere, a list exists. The list has rows: Alice, 1000. Bob, 500. Charlie, 250. To send money, you update the list. Whoever controls the list controls everything in it. Every programmable blockchain today uses some version of this model. Your assets are entries in someone else's database.

**The Physical Property Model.** You hold a thing. The thing has an identity, a type, and an owner. To send it, you hand it over. The thing moves from your possession to theirs. This is how cash works. How gold works. How a deed to a house works. The physical world settled on this model because it is the only one where ownership is independent of the custodian.

LUGET uses the second model. Every asset in the LUGET VM is an object—a discrete, identifiable, self-contained thing. This is not a metaphor. It is the literal data structure the virtual machine operates on.

### 3.2 What an Object Is

An object in LUGET is a structured piece of data with exactly four mandatory fields.

That is the entire structure. Four fields. The simplicity is the point.

In a traditional blockchain, a token in your wallet is actually a number stored inside a contract, inside a mapping, keyed to your address. You do not hold the token. The contract holds everything. You hold a permission slip that the contract may or may not honor.

In LUGET, the object is in your account. The runtime enforces this at the level of the state trie. Your wallet contains the actual objects you own, the way a physical wallet contains actual banknotes.

### 3.3 The Three Forms of Ownership

An object can be in exactly one of three ownership states.

**Address-Owned.** The owner field contains a user's public key hash. Only a transaction signed by that address can access the object. This is as close to holding physical cash as a digital system can get.

**Object-Owned (Composed).** The owner field contains another object's ID. This object is physically inside another object. To move it, you go through the parent's code. This is how physical containers work: a document inside a safe inside a vault. Each layer enforces its own access control.

**Shared (Immutable Reference).** The owner field contains a special constant meaning "everyone can read, no one can modify." Used for public oracles, protocol parameters, and registries that must never be corrupted.

### 3.4 Types: The Blueprint That Prevents Bugs

Every object has a Type. The Type is a module deployed on-chain that defines the structure of the object's data, the functions that can operate on it, and the four abilities.

Abilities are the security innovation. They are four boolean flags declared at the Type level. Once deployed, they cannot be changed.

**Copy.** If absent, the object cannot be duplicated. Money types never have Copy. The runtime rejects any operation that would produce a duplicate.

**Drop.** If absent, the object cannot be silently deleted. Money types never have Drop. An asset can only be destroyed by an explicit function in its own Type module.

**Store.** If present, the object can be placed inside another object. Money has Store—it should be storable in vaults and wallets.

**Key.** If present, the object has a globally unique ID and can be owned. Money has Key—it persists across transactions and can be held.

### 3.5 What This Prevents

| Vulnerability | How Traditional Chains Handle It | How LUGET Handles It |
| :--- | :--- | :--- |
| **Infinite minting** | Developer must remember supply caps | Copy absent on monetary types. Duplication rejected at runtime. |
| **Lost funds** | Developer must handle all transfer paths | Drop absent on monetary types. Silent deletion rejected at runtime. |
| **Re-entrancy** | Developer must follow complex patterns | Objects owned directly. No contract holds your assets to re-enter. |
| **Approval abuse** | Developer must implement approve/transferFrom safely | Not needed. Ownership transfer is a native runtime operation. |
| **Integer overflow** | Developer must use SafeMath or compiler checks | VM-level checked arithmetic. Overflow aborts the transaction. |

In a traditional blockchain, security is a developer responsibility. In LUGET, security is a language and runtime property. The platform is secure by default.

### 3.6 Parallel Execution

Because objects have explicit owners and IDs, the VM can determine whether two transactions conflict by comparing the objects they touch. Disjoint sets execute in parallel. Overlapping sets serialize deterministically.

This requires no sharding configuration, no Layer-2 rollup, no developer annotation. The VM infers it from the object IDs. The performance ceiling is the independence of the workload, not the speed of a single execution thread.

### 3.7 The Wallet Revolution

In traditional blockchains, a wallet is a signing device. It can approve transactions. It cannot hold assets—because assets live in contracts.

In LUGET, a wallet is a container. It literally holds the objects you own. When you open your LUGET wallet, you see your assets: three Coin<LGT> objects of different denominations. An NFT<Art> from a collection. A Loan<Collateral> representing your position in a lending protocol. A DAO<Membership> granting voting rights.

Sending an NFT is moving the object to the recipient. Your wallet is a vault, an inventory, and a portfolio manager—not just a key fob for contracts that hold your things.

---

## 4. The Firewalled Bridge: How Value Moves Safely

### 4.1 The Problem No One Solved

Every blockchain that connects to another blockchain faces the same question: how does value cross the boundary without introducing a single point of failure?

The industry's answer has been bridges—third-party applications that hold assets on one chain and issue representations on another. The bridge contract is a custodian. If it is exploited—and bridges have been exploited for billions of dollars—the assets are gone. The bridge is a single point of failure for all value that crosses it.

LUGET rejects this model entirely. The bridge between Core and VM is not an application. It is a protocol-level primitive enforced by the same validator set that secures both domains. Its security depends on the consensus mechanism, cryptographic verification of state proofs, and an independent committee of light clients that provide a second layer of attestation.

### 4.2 The CLock: A Vault with Rules

The fundamental primitive of the LUGET bridge is the CLock (Collateralized Lock). A CLock is a special type of UTXO that lives on the LUGET Core. It is not a smart contract. It is a first-class object in the Core protocol.

When Alice wants to use her LGT inside the VM, she creates a CLock. Her LGT leaves her direct control and enters the CLock. It is now frozen on Core. It can only be released through one of two paths: a verified withdrawal from the VM, or the emergency unilateral close if the VM fails. There is no third path.

### 4.3 The Deposit Path: Core to VM

The deposit is a four-step process that creates a provable, one-way link from a frozen UTXO to a living object in the VM.

**Step 1: The Freeze.** Alice creates a CLock UTXO containing 1000 LGT.

**Step 2: The Commitment.** The Core block includes the CLock in its Bridge In merkle tree. This commitment is permanent and immutable.

**Step 3: The Attestation.** The Bridge Light Client Committee (BLCC)—100 randomly selected, staked non-validators producing threshold signatures—independently verifies the Core block and attests to the CLock's existence.

**Step 4: The Mint.** The VM's Bridge Module verifies both the merkle proof and the BLCC attestation. If valid, it creates a Coin<LGT> object owned by Alice. The frozen UTXO is now backed by a living asset.

### 4.4 The Withdrawal Path: VM to Core

The withdrawal is where the firewall earns its name. It is deliberately slower and more heavily verified than the deposit.

**Step 1: The Burn.** Alice sends her Coin<LGT> to the Bridge Module's withdraw function. The object is destroyed.

**Step 2: The Epoch Finalization.** At epoch end, validators produce a final state root recording the destruction. This is committed to the Core chain.

**Step 3: The Mandatory Delay.** Withdrawals from epoch N are only claimable after epoch N+1 is finalized. This creates a minimum 12-minute window during which the entire network can observe the state transition. A fraudulent withdrawal would be detected before any LGT can escape.

**Step 4: The Claim.** Alice submits a merkle proof that her withdrawal was recorded in a finalized epoch. Core validators verify it. If valid, the CLock is destroyed and Alice receives a standard UTXO.

The mathematical invariant: the amount of LGT released on Core always equals the amount of Coin<LGT> destroyed in the VM.

### 4.5 The Emergency Escape

If the VM fails completely and stops producing epochs for 10,000 blocks (approximately 2 days), the unilateral close path activates. Alice signs a Core transaction that spends her CLock directly back to herself, paying a 0.1% penalty fee to Pool A. No VM cooperation required.

### 4.6 The Managed Pause

If the VM experiences a recoverable failure, the Core Council can trigger a Managed Pause, freezing the unilateral close countdown for a maximum of 14 days. The pause cannot be renewed without LGT holder ratification.

### 4.7 The Bridge Light Client Committee

The BLCC consists of 100 randomly selected, staked non-validators, rotated each epoch. Their only job is to observe Core blocks and produce threshold-signed attestations. An attestation requires 80 of 100 signatures. A committee member who signs a false attestation has their entire stake slashed.

The BLCC is statistically independent of the validator set. To attack the bridge, an adversary must corrupt both the validator supermajority and 80 of 100 randomly selected, anonymous light clients. The cost is multiplicative.

### 4.8 The Three Guarantees

1. **No Inflation.** The total Coin<LGT> supply in the VM always equals the total LGT frozen in CLocks.
2. **No Unauthorized Exit.** Every withdrawal is verified by Core against a finalized, immutable state root.
3. **No Permanent Trap.** If the VM dies, every depositor reclaims their LGT through the unilateral close.

---

## 5. Who Secures LUGET: The Validator Economy

### 5.1 The Security Question

LUGET validators must secure two domains with fundamentally different risk profiles. The Core is static, simple, and low-throughput. The VM is dynamic, complex, and high-throughput. A validator who processes Core transactions but skips VM execution is only doing half the job.

### 5.2 The Dual Duty

Every validator operates as a Core Sequencer (ordering UTXO transactions, attesting to blocks) and a VM Executor (executing smart contract bytecode, producing state roots). Refusing either duty is recorded as a liveness failure. The two duties are inseparable.

### 5.3 The Two Revenue Pools

**Pool A: The Core Security Budget.** Funded by monetary expansion (decaying from 1.5% annually), CLock creation fees, and unilateral close penalties. Distributed pro-rata by stake weight. This guarantees Core security even when the VM is quiet.

**Pool B: The Execution Marketplace.** Funded by compute fees, storage rent, and priority tips. Distributed pro-rata by execution work performed. This scales VM security with VM demand.

### 5.4 The Uptime Multiplier

Every epoch, each validator receives an uptime score between 0.0 and 1.0. The score measures the proportion of assigned duties completed successfully across both domains.

A validator with 99% uptime receives 99% of both pools. Neglecting either duty reduces income from both.

### 5.5 The Staking Requirement

Validators must lock a minimum of 32,000 LGT in a Stake UTXO on Core. The stake serves as a security deposit. Validators can accept delegation from other holders, with a minimum delegation of 1 LGT.

### 5.6 Slashing: The Four Fatal Sins

**Malicious Offenses (Full Stake Burned):**
- Double-Sequencing: Proposing two conflicting Core blocks. 100% slashed.
- Double-Execution: Signing two conflicting VM state roots. 100% slashed.

**Operator Faults (Partial Slash, Delegators Protected):**
- Invalid State Root: 10% of self-bonded stake slashed at 3x multiplier. Delegated stake unaffected.
- Liveness Dead Zone: 2% per missed epoch after the 5th consecutive.

All slashing proceeds are burned. A slash is a deflationary event benefiting all LGT holders.

### 5.7 The MEV Challenge

**Proposer-Builder Separation (PBS).** The VM enforces separation between block builders (who optimize transaction ordering) and block proposers (who select the most profitable valid block). Validators earn MEV revenue without controlling extraction.

**MEV Fee Floor.** 25% of priority tips and MEV revenue is routed to a Public Goods Pool, distributed to all LGT holders or burned.

### 5.8 The Economic Flywheel

More users generate more VM activity, producing higher Pool B fees. Higher validator revenue attracts more stake. Deeper security attracts more users. During bear markets, Pool A provides the floor. During bull markets, Pool B provides the upside.

---

## 6. Who Decides: The Governance Architecture

### 6.1 The Problem with Blockchain Governance

Founder rule is fast but fragile. Token voting is democratic in appearance but concentrates power among whales. LUGET distributes power across four institutions, each constrained by the others.

### 6.2 The Four Institutions

| Institution | Composition | Domain | Primary Power |
| :--- | :--- | :--- | :--- |
| **Core Council** | 7 elected members, 5-of-7 multi-sig | Core parameters | Fast adjustments, emergency pause |
| **VM Council** | 15-25 technical members, elected | VM protocol | Upgrade proposals, gas schedule |
| **Monetary Commission** | 3 oversight members, appointed | Monetary policy | Emergency freeze only |
| **LGT Holders** | All staked LGT holders | Both domains | Final veto, constitutional amendment |

### 6.3 The Core Council

Seven members elected via ranked-choice voting. Staggered 4-year terms with elections every 2 years. Can adjust Core block size and CLock fees within constitutional ranges. Can trigger Managed Pause. Cannot touch the VM, the supply cap, or the firewall. Subject to dissolution by 66% holder vote and annual random recall.

### 6.4 The VM Council

Fifteen to twenty-five technical members elected via approval voting every 18 months. Proposes VM upgrades with a 30-day timelock and holder veto. Cannot modify the Bridge Module or firewall invariants. An early-era Type deployment whitelist expires automatically at Year 5.

### 6.5 The Monetary Commission

Three members appointed by bicameral confirmation. Monetary parameters are algorithmic and hardcoded. The Commission's sole extraordinary power is declaring a Monetary Emergency—requiring unanimous vote, published cryptographic proof, 14-day maximum duration, and mandatory holder ratification. False declaration results in permanent removal and lifetime ban.

### 6.6 The LGT Holder Veto

Standard veto: 33% of staked LGT blocks any governance action. Firewall veto: 15% triggers a binding referendum. Constitutional amendment: 75% active stake participation, 80% approval, 6-month timelock.

Active stake is defined as LGT moved, staked, or voted within 4 years. Dormant stake is excluded from quorum and subject to a 2% annual burn, recycling inert supply into active hands.

### 6.7 Why This Architecture Endures

Each institution constrains the others. A whale cannot force change unilaterally. A captured Council can only do limited damage before the next election. A malicious upgrade must survive a 30-day public review. A false emergency destroys the Commissioners who declared it. The Constitution requires overwhelming consensus to amend.

### 6.8 The Founder's Role

The founder has no special governance authority. No admin key. No veto. No permanent Council seat. The founder participates identically to all other LGT holders. LUGET is designed to function whether the founder remains involved for one year or zero.

---

## 7. How LUGET Is Born: The Genesis Distribution

### 7.1 The Question Every Blockchain Must Answer

The distribution of a blockchain's genesis supply determines its power structure, its regulatory exposure, and its cultural DNA. A chain that begins with insiders enriched rarely outgrows that original sin.

LUGET's answer: zero insiders. No premine. No venture capital. No founder tokens. No private sale. One hundred percent of supply is earned through work.

### 7.2 The Total Supply

| Category | Supply | Percentage | Duration | Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Epoch 0: Primordial Mining** | 20,000,000 | 20% | 2 years | CPU proof-of-work |
| **Epoch 1: Security Bootstrapping** | 25,000,000 | 25% | 2 years | Amplified proof-of-stake |
| **Epoch 2: Builder's Fund** | 25,000,000 | 25% | 10 years | Vested community treasury |
| **Epoch 3: Bridge Incentives** | 10,000,000 | 10% | 2 years | Capital import rewards |
| **Reserve: Perpetual Inflation** | 20,000,000 | 20% | ~140 years | Decaying monetary expansion |
| **Total** | **100,000,000** | **100%** | | |

### 7.3 Epoch 0: Primordial Mining (Years 0-2)

The first LGT is mined into existence through RandomX, a proof-of-work algorithm optimized for general-purpose CPUs. No ASICs. No GPU farms. A student with a laptop and a retiree with a desktop compete within an order of magnitude.

Mining runs for 24 months. The block reward is constant, calibrated to reach 20 million LGT at the end of Month 24. Progressive difficulty per address tilts the field toward broad distribution. Mining License Bonds prevent Sybil attacks. A 6-month lock prevents mine-and-dump dynamics.

Block zero is empty. No LGT exists before the first mined block. The founders mine alongside everyone else.

### 7.4 Epoch 1: Security Bootstrapping (Years 2-4)

Amplified staking rewards incentivize the transition to proof-of-stake. The first year offers 3x the base reward rate. The second year offers 1.5x. A native liquid staking protocol allows holders of any amount to delegate and earn.

### 7.5 Epoch 2: The Builder's Fund (Years 0-10)

25 million LGT vests linearly over 10 years into a 5-of-9 multi-sig treasury. Signers are drawn from the Core Council, VM Council, and annual holder elections. Every disbursement includes an on-chain Spend Justification memo. Beneficial ownership attestation is required for grants over 50,000 LGT. No single beneficial owner may receive more than 5% of annual disbursements. Unspent LGT at Year 10 routes to Pool A.

### 7.6 Epoch 3: Bridge Incentives (Years 2-4)

10 million LGT distributed over 24 months to addresses that hold bridged external assets in the VM. Distribution is proportional to time-weighted average portfolio value. LGT itself does not count. Only external capital import is rewarded.

### 7.7 The Immaculate Conception

LUGET was born from an empty block. No premine. No venture capital. No insider allocation. The first LGT was mined by ordinary people on ordinary computers. Those miners became the first stakers. A community treasury funds the builders. A bridge incentive program rewards capital importers. Permanent, decaying inflation funds validators forever. Every LGT is earned. Zero LGT is granted.

---

## 8. How to Stay Safe: Scam Prevention on LUGET

### 8.1 The Honest Warning

Blockchains are permissionless. Anyone can build on them, send you tokens, create official-looking websites, direct-message you claiming to be a team member, or deploy a contract with LUGET in its name. This openness is a feature. It also means bad actors will try to exploit it.

### 8.2 The Golden Rules

**Rule 1: No one from LUGET will ever send you a direct message first.** Any DM claiming to be from the team is a scam.

**Rule 2: LUGET will never have a presale, private sale, or early access program.** Any offer of early LUGET tokens is a scam.

**Rule 3: Your seed phrase is for your eyes only.** Never enter it into a website, share it in a message, or store it digitally.

**Rule 4: Verify before you trust.** Check `luget.org/verify` for the definitive list of official channels.

**Rule 5: Simulate the transaction before you sign.** The official wallet shows you exactly what will happen. Trust the simulation, not the promise.

### 8.3 The Scams You Will Encounter

**Fake Mining Software.** Download only from `github.com/luget-chain`. Verify cryptographic signatures. The official miner never asks for your seed phrase.

**Fake Staking Services.** Stake through the official wallet or the native liquid staking protocol. No legitimate staking service requires you to send LGT to an arbitrary address.

**Fake Bridge Interfaces.** The bridge is built into the wallet. You do not need to visit a website. The wallet warns you if an interface is unverified.

**Impersonation Accounts.** Check official channels via the verification page. The founder will never announce a giveaway requiring you to send funds.

**Fake LUGET Tokens on Other Chains.** LGT is the native asset of the LUGET blockchain. It is not an ERC-20 token on Ethereum or any other chain.

**The "Urgent Announcement."** Scammers create false urgency. Verify any announcement across at least two official channels before acting.

### 8.4 Security Features Built Into LUGET

**Transaction Simulation.** The wallet simulates every transaction before you sign. A malicious contract cannot hide its effects.

**Wallet Warnings.** Transactions sending more than 50% of your balance trigger a full-screen red warning. Unverified contracts show a yellow caution.

**On-Chain Registry.** Verified projects, validators, and services register their identities on-chain. The wallet checks this registry.

**Scam Database.** The LUGET Security Council maintains a public, cryptographically signed database of known scam addresses and domains.

**Cryptographic Signing.** All official software is signed. Verify signatures before running anything.

### 8.5 What To Do If Something Goes Wrong

1. Stop interacting. Do not send more transactions.
2. Report to the Security Council.
3. Move remaining funds to a new wallet if your key may be compromised.
4. Warn the community with a clear, factual summary.
5. Understand that blockchain transactions are irreversible. Prevention matters more than recovery.

### 8.6 The Scammer's Weakness

Scammers rely on ignorance and isolation. You defeat them by being informed and connected. Read this section before using LUGET. Bookmark the verification page. Ask questions in official channels before acting on something unexpected. If someone demands you act quickly and privately, that is proof they are a scammer.

---

## 9. The Road Ahead: LUGET's Path to Mainnet

### 9.1 The Honest Timeline

Building a new Layer-1 blockchain is one of the hardest engineering projects in computer science. The timeline below is an honest estimate. No dates are promised. This is a plan, subject to reality, published transparently so the community can hold the project accountable.

### 9.2 The Five Phases

**Phase 0: Foundation (Year 1).** Assemble the core team. Build the research simulator. Publish the formal Yellowpaper. Open the research forum. Prove the architecture works before building it.

**Phase 1: Public Testnet (Year 2).** Launch the LUGET Pre-Release Network. Onboard 50-100 independent validators. Deploy the VM and bridge. Release developer tooling. Complete security audits.

**Phase 2: Mainnet Genesis and Epoch 0 (Year 3).** Mine the genesis block publicly. Begin the 24-month mining era. Activate the bridge and VM at month 6. Open the Bridge Incentive Program.

**Phase 3: The Proof-of-Stake Transition (Year 4).** Mine the final PoW block. Launch PoS with amplified staking rewards. Hold first governance elections. Begin Builder's Fund disbursements.

**Phase 4: Maturation and Steady State (Years 5+).** Type deployment gate expires. Builder's Fund sunsets at Year 10. First inflation halving at Year 8. Founder becomes unnecessary. LUGET runs itself.

### 9.3 What Must Go Right

Technical execution. Community formation. Security under fire. Funding without capture.

### 9.4 What Happens If Things Go Wrong

If the simulator reveals a flaw, the design is revised. If the testnet fails, launch is delayed. If mining concentrates, parameters are adjusted. If funding runs out, the specification remains as a public good. The idea is harder to kill than the project.

### 9.5 The Present Moment

LUGET is in Phase 0. This Litepaper is the first public artifact. No tokens are for sale. No allocations are offered. No promises are made about returns or value. LUGET is a technical project with a social mission: to give the internet a blockchain that is both sound money and a safe application platform, with no compromise to either, and no enrichment of insiders along the way.

Join the forum. Read the Yellowpaper when it is published. Mine in Epoch 0. Build on the VM. Stake when the transition arrives. LUGET is not a product you buy. It is infrastructure you contribute to. The work is beginning.

---

## 10. Founder's Statement

My name is Kipngetich Clinton. I am a civil engineering graduate from Kenya. I live in a rural village called Waigeri in Bomet County. I am unemployed. I have no venture capital backing. I have no Silicon Valley network. I have no formal degree in computer science.

What I have is time, curiosity, and a conviction that the internet's financial infrastructure should belong to everyone who contributes to it—not just to those who were early, connected, or wealthy enough to buy their way in.

I did not set out to design a blockchain. I set out to understand why the ones that existed forced a choice between sound money and useful applications, and why every new chain seemed to begin with insiders enriching themselves before the public could participate. The more I studied, the more I realized these were not separate problems. They were symptoms of the same architectural and cultural failures. The systems were designed to concentrate power. The distributions were designed to concentrate wealth. The governance was designed to protect both.

So I started thinking. What if you could separate monetary integrity from programmability at the protocol level, the way the physical world separates a gold vault from the lending desk upstairs? What if you could build a smart contract virtual machine where assets were things you actually own, not entries in someone else's database? What if you could fund a blockchain's development through a transparent community treasury instead of a private sale to venture capitalists? What if the people who build, mine, stake, and import capital were the only people who ever received the native asset—zero to insiders, zero to founders, zero to anyone who simply showed up early with a check?

These questions became LUGET.

The name LUGET is a word from Kipsigis, my mother tongue. It means battlefield. I chose it as a reminder that competition is constant and the field is never level. I am building from a rural village in a country that the technology industry overlooks. I know what an unfair playing field looks like. LUGET is designed to be fair—not because fairness is a nice idea, but because I have lived the alternative.

This document describes the architecture we have designed. It is technically ambitious. It will be difficult to build. It requires world-class engineers, cryptographers, and community organizers who believe that a blockchain can be both sound money and a safe application platform without compromise to either. I do not pretend to have all the skills needed. What I have is the architecture, the conviction, and the willingness to be the first person to mine, stake, and build—on identical terms to everyone else.

**My commitments to you are these:**

I will mine alongside you during Epoch 0, using ordinary hardware, with my mining addresses published and my total accumulation capped at 1% of the Epoch 0 supply. Any excess I earn will be verifiably donated to the Builder's Fund.

I will never serve on the Core Council, the VM Council, or the Monetary Commission. I will never hold a key to the Builder's Fund multi-signature. I will never vote with my personal stake in governance.

I will never ask you to send me money. LUGET has no presale, no private allocation, and no token sale of any kind. If anyone—including someone claiming to be me—offers you early LUGET tokens, they are lying.

I will work to make myself unnecessary. My goal is that by the time governance elections are held and the proof-of-stake transition is complete, LUGET will function without me. The architecture will hold. The community will govern. The chain will produce blocks whether I am present or not.

If I break these commitments, I expect you to call me out publicly, fork the chain if necessary, and continue without me. LUGET does not belong to me. It belongs to the people who mine it, stake it, build on it, and secure it.

**What I am afraid of:**

I am afraid that LUGET will attract people who see it as a vehicle for speculation rather than infrastructure. I am afraid that the pressure to grow fast will override the commitment to grow fairly. I am afraid that the community will build the wrong thing—a casino on top of a vault—and call it success.

I am also afraid that my own limitations will slow the project. I am not a distributed systems engineer. I am not a cryptographer. I am a civil engineering graduate with a diploma, a laptop, and an internet connection. I need people who are better than me at almost everything. This document is my invitation to them.

**What I believe success looks like:**

In ten years, if someone in a village like mine can hold LGT and know that their money is sound, use applications on the LUGET VM and know that their assets are safe, and participate in governance and know that their vote counts equally—then LUGET has succeeded.

In ten years, if my name is barely remembered and the chain runs itself—then I have succeeded.

This is the battlefield. The ground is open. The rules are published. No one begins with an advantage they did not earn.

Let's build.

---

**Kipngetich Clinton**
Waigeri, Bomet County, Kenya

---

*This Litepaper is a living document. The formal LUGET Yellowpaper, containing complete technical specifications, formal proofs, and implementation details, is forthcoming at [github.com/luget-chain/yelowpaper](https://github.com/luget-chain/yelowpaper).*
