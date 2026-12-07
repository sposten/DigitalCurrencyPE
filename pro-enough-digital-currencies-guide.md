# The "Pro Enough" Guide to Digital Currencies

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or a young engineer, you've heard about digital currencies from every direction at once: a friend who swears Bitcoin is the future, a professor who calls it a bubble, a headline about a billion-dollar hack, a bank announcing a "tokenized" something, and a central bank quietly testing a digital version of its own money. It's a lot of noise, and most of it is about prices.

This guide ignores the prices and looks at the machinery: hash functions, digital signatures, peer-to-peer networks, consensus protocols, virtual machines and some of the most attacked code on the planet. Those ideas show up far beyond crypto, in Git, package signing and secure boot, so understanding them makes you a better engineer whatever you build.

Being **Pro Enough** here doesn't mean predicting markets or memorizing every token. It means you can explain how a Bitcoin transaction gets confirmed, read a block explorer without guessing, write and test a small smart contract, keep keys safe, spot a scam from across the room, and hold an informed opinion in the policy and energy debates. That's a skill set employers, regulators and your own wallet will thank you for.

The guide is laid out like a course. Part 1 covers money itself and the kinds of digital money that exist today. Part 2 builds the cryptography you need, with code you can run. Parts 3 and 4 take Bitcoin and Ethereum apart, piece by piece. Part 5 is a hands-on lab, done entirely on test networks with play money: wallets, faucets, a Bitcoin node on your laptop and a smart contract you write, test and deploy yourself. Part 6 is the real world: security, exchanges, scams, central bank digital currencies, regulation, taxes, energy and careers, ending with a troubleshooting playbook.

> [!IMPORTANT]
> **This is not financial advice.** This guide is educational and engineering-focused. It does not recommend buying, selling or holding any asset, and it doesn't quote or predict prices. Nothing here is legal or tax advice either. Every hands-on exercise uses **test networks and free test coins with no monetary value**. If you ever decide to put real money into anything, do your own research and talk to a qualified, licensed professional first.

*Last updated: December 2026. Regulation, network upgrades, testnet names and faucet sites change fast in this field, so double-check anything dated before you rely on it.*

---

## Part 1: Money, Then and Now

Before we can talk about digital *currencies*, we need to be clear about what a currency is in the first place, and how much of today's "normal" money is already digital.

### 1. What Money Is and Does (and the 90-Second History)

#### Why It Matters
Every design in this guide is an attempt to answer one question: *how do strangers agree on who owns what, without being able to cheat?* Money is humanity's oldest answer to that question. Once you see money as a shared record-keeping system rather than a physical thing, Bitcoin, stablecoins and central bank digital currencies stop looking like magic and start looking like engineering trade-offs.

#### The Three Jobs of Money
Economists usually say money does three jobs:

| Job | What It Means | Everyday Example |
| :--- | :--- | :--- |
| **Medium of exchange** | People accept it in trade | You pay for lunch without bartering your textbook |
| **Unit of account** | Prices are measured in it | The menu says 12 dollars, not "a third of a textbook" |
| **Store of value** | It holds purchasing power over time | Your paycheck still buys groceries next month |

Good money is also **durable**, **portable**, **divisible**, **fungible** (any one unit is as good as another) and **hard to counterfeit**. Keep that list handy. Every digital currency design trades some of these properties against others, and you'll be able to judge them yourself.

#### The 90-Second History
1. **Barter and credit (prehistory):** Swapping goods directly is clumsy, because you need a "double coincidence of wants": the person with the fish has to want your firewood, right now. In practice, small communities ran on informal credit and memory: *you owe me one*.
2. **Commodity money:** Shells, salt, cattle and metals worked because they were scarce and widely wanted. On the island of Yap, huge stone discs changed owners without moving at all; everybody simply remembered who owned which stone. That's a shared ledger in human memory, and it's a surprisingly good mental model for a blockchain.
3. **Coins (around the 7th century BCE):** The kingdom of Lydia, in what is now Turkey, is generally credited with early standardized metal coins. A ruler's stamp vouched for weight and purity, so you didn't have to test the metal every time.
4. **Paper money:** China used paper notes about a thousand years ago. Later, European banks issued notes that were receipts for gold or silver held in a vault. Paper was lighter than metal and only as good as the issuer's promise.
5. **The gold standard and its end:** For long stretches, major currencies were convertible into gold at a fixed rate. In August 1971 the United States stopped converting dollars into gold for other governments, and the world settled into the modern system.
6. **Fiat money:** Today's dollars, euros and yen are **fiat** money: not backed by a commodity, but valuable because governments accept them for taxes, laws make them legal tender, and central banks manage their supply. Fiat money's value rests on trust in institutions.
7. **Digital bank money:** Most of the money you "have" is now just a number in your bank's database. The next section explains why that matters so much.

> [!NOTE]
> **The big idea:** Money has always been a ledger: a record of who owns what, plus rules for updating it. The only question is *who keeps the ledger*, and *why should we trust them?* Stone discs, banks, central banks and blockchains are different answers.

> **Try It Yourself (5 mins):** Pick three things people have used as money (say gold coins, a bank balance, and a gift card). Score each one from 1 to 5 on durable, portable, divisible, fungible and hard to counterfeit. Notice which properties each one sacrifices. You'll do the same exercise for Bitcoin and stablecoins later.

---

### 2. Most Money Is Already Digital: Bank Deposits and Payment Apps

#### Why It Matters
People often say "digital currency" as if it's new. It isn't. The vast majority of money in a modern economy exists only as entries in bank computers. Understanding how that system works shows you exactly which problems cryptocurrencies tried to solve, and which ones they didn't.

#### Two Kinds of Money You Already Use
- **Central bank money:** issued directly by a central bank (the Federal Reserve, the European Central Bank and so on). The public mostly touches it as **cash**. Commercial banks also hold central bank money in **reserve accounts** at the central bank.
- **Commercial bank money:** your checking account balance. It's a **liability of your bank**: a promise that the bank owes you that many dollars. Banks create most of this money when they make loans, and it's protected by regulation, supervision and (up to limits) **deposit insurance** such as the FDIC in the United States.

Think of it like a two-level building. The central bank's ledger is the foundation; it records how much each bank holds. Each bank's ledger sits on top and records how much each customer holds. When you pay someone at a different bank, the two banks update their customer ledgers and then settle between themselves using central bank money.

#### How a "Simple" Payment Actually Moves
When you tap a card or send money through an app, several systems may be involved:

| Rail | What It Does | Speed |
| :--- | :--- | :--- |
| **Card networks** (Visa, Mastercard) | Authorize the purchase instantly; banks settle later | Seconds to approve, a day or more to settle |
| **ACH** (US batch transfers) | Payroll, bill pay, bank-to-bank transfers | Same day to a few days |
| **Wire transfers** | Large-value, bank-to-bank, often via the central bank | Same day |
| **Instant payment systems** (FedNow and RTP in the US, SEPA Instant in Europe, UPI in India, Pix in Brazil) | Real-time account-to-account transfers | Seconds |
| **Payment apps** (PayPal, Venmo, Cash App, Zelle and others) | A friendly front end and their own ledgers on top of the bank rails | Instant in the app; bank settlement varies |

A payment app balance is usually a claim on the app company, which holds the money in bank accounts. That's a subtle but important point we'll come back to with exchanges: **whoever keeps the ledger holds your money**, and the protections you have depend on who that is.

#### What the Traditional System Does Well (and Not So Well)
The bank system is fast domestically, reversible for fraud, insured and accepted everywhere. Its weak spots are slow, costly cross-border payments, people locked out of banking, and a few intermediaries that can freeze or block payments. People weigh those trade-offs very differently, which is why this topic gets heated.

> **Try It Yourself (5 mins):** Look at a recent card statement or a banking app. Find a transaction that shows "pending" and later "posted." That gap is the difference between *authorization* and *settlement*. Write one sentence explaining who owed whom money during that gap.

---

### 3. The Five Kinds of Digital Money (and How They Differ)

#### Why It Matters
"Crypto," "stablecoin," "CBDC" and "tokenized deposit" get thrown around as if they're the same thing. They aren't. The single most useful question to ask about any digital money is: **whose liability is it, and what happens if they fail?**

```mermaid
flowchart TD
    Q["Who stands behind it?"] --> CB["Central bank"]
    Q --> BK["Commercial bank"]
    Q --> CO["Private company"]
    Q --> NO["Nobody: protocol rules only"]
    CB --> CBDC["CBDC (digital cash)"]
    BK --> DEP["Bank deposits and payment apps"]
    BK --> TD["Tokenized deposits"]
    CO --> SC["Fiat-backed stablecoins"]
    NO --> CC["Cryptocurrencies like Bitcoin and Ether"]
```

#### The Comparison Table

| Type | Issuer / Liability | Ledger | Example | Main Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Bank deposits and payment apps** | Your bank (or the app company) | Private bank databases | A checking account | Bank or app failure, mitigated by insurance and regulation |
| **Cryptocurrencies** | Nobody; units are created by protocol rules | Public blockchain | Bitcoin, Ether | Price volatility, key loss, scams, software bugs |
| **Stablecoins** | A private issuer promising a fixed value (often one dollar) | Public blockchain | USDC, USDT | The issuer's reserves, honesty and ability to redeem |
| **CBDCs** | The central bank directly | Usually a central-bank-run system | China's e-CNY (in its original design), the Bahamas' Sand Dollar | Privacy and design trade-offs; political and policy risk |
| **Tokenized deposits** | A commercial bank | Blockchain or bank-run shared ledger | Bank pilots for business payments | Same as bank deposits, plus new tech risk |

Key distinctions: **cryptocurrencies are bearer assets** (whoever controls the key controls the coins, and there's no bank to call); **stablecoins are IOUs on a blockchain**, only as good as the issuer's reserves and willingness to redeem; **CBDCs are digital central bank money**, which is why banks and privacy advocates watch their designs closely (China's e-CNY blurred the line in 2026, Section 36); and **tokenized deposits** are ordinary bank money on new plumbing.

> [!TIP]
> **One question cuts through the jargon:** "If this goes wrong, who owes me, and what can I do about it?" Ask it about any app, coin or token. If the honest answer is "nobody, and nothing," you're dealing with a bearer asset, and you're your own bank.

> **Try It Yourself (5 mins):** Go back to your scoring sheet from Section 1. Add rows for a bank deposit, a cryptocurrency, a fiat-backed stablecoin and a CBDC, and fill in the "who owes me?" column for each.

---

### 4. How to Learn This Safely: Testnets, Tools and Ground Rules

#### Why It Matters
Most guides to this topic start with "buy a little to learn." This one doesn't, and you don't need to. Every major blockchain runs **test networks** (testnets) that behave like the real thing but use coins with no value. Engineers use them every day to build and test software. You'll do the same.

#### Mainnet vs. Testnet vs. Local Network

| Network Type | What It Is | Coins Worth Money? | Examples |
| :--- | :--- | :--- | :--- |
| **Mainnet** | The real, production network | Yes | Bitcoin, Ethereum mainnet |
| **Public testnet** | A shared practice network, run by volunteers and companies | No | Bitcoin **signet** and **testnet4**; Ethereum **Sepolia** and **Hoodi** |
| **Local devnet** | A private chain on your own laptop | No | Bitcoin **regtest**; Ethereum **Anvil** (from Foundry) |

Local devnets are the best place to start: you can make blocks instantly, reset everything in a second, and nobody else is involved. Public testnets are next: they feel like the real network (other people, real block explorers, real delays) without the risk.

> [!NOTE]
> **Testnets change.** Ethereum has retired several testnets over the years (Ropsten, Rinkeby, Goerli and Holesky are gone). As of December 2026, **Sepolia** is the testnet recommended for application and smart contract developers, with its support extended into 2027, and **Hoodi** is aimed at validator and staking testing. Bitcoin's older testnet3 has largely given way to **signet** and **testnet4**. Always check the network's official docs for the current recommendation.

#### Your Lab Kit
You'll need macOS, Linux or Windows with WSL2 (*the Pro Enough New User's Guide to Linux* covers WSL2 and the terminal), plus **Python 3** and **OpenSSL** for Part 2. Part 5 adds **Bitcoin Core**, **Foundry** and a browser wallet used only with test accounts; install them when you get there.

#### Ground Rules for the Whole Guide
1. **Separate test from real.** Use a fresh wallet and fresh keys for everything in this guide. Never import a seed phrase that has held real money into a tool you're experimenting with.
2. **Never pay for test coins.** Testnet coins are free from **faucets**. Anyone selling them, or asking you to "verify" with a real deposit, is running a scam.
3. **Never share a seed phrase or private key.** Not with a "support agent," not with a website, not with a friend helping you debug. The real ones stay offline; the test ones stay on your machine.
4. **Read before you sign.** Every wallet pop-up is a legal-grade signature on a public ledger. If you don't understand what it does, cancel.
5. **Verify downloads.** Get software from official sites and check checksums or signatures. Crypto users are a favorite target for fake apps.

> [!WARNING]
> **Test keys are still keys.** The habit you build on testnets is the habit you'll keep. Treat every key in this guide as if it guarded real money, and you'll never have a bad day on mainnet.

> **Try It Yourself (3 mins):** Check that you have the basics ready:
> ```bash
> python3 --version
> openssl version
> printf 'pro enough' | shasum -a 256    # macOS (Linux also has sha256sum)
> ```
> If all three print something sensible, you're ready for Part 2.

---

## Part 2: Cryptography Foundations

Three ideas carry almost the entire weight of every blockchain: **hash functions**, **digital signatures** and **Merkle trees**. You don't need to understand the math inside them to be Pro Enough; you need to know what each one *guarantees* and what it doesn't. Let's build each one with code you can run.

### 5. Hash Functions: Fingerprints for Data

#### Why It Matters
Hashes are everywhere in this field: they link blocks together, form addresses, power proof of work and identify transactions. If you only learn one cryptographic primitive, make it this one.

#### The Idea
A **cryptographic hash function** takes any input (a word, a file, a whole movie) and produces a fixed-size output called a **hash** or **digest**. Think of it as a fingerprint for data. Bitcoin uses **SHA-256** (256-bit output, shown as 64 hex characters); Ethereum mostly uses **Keccak-256**, a close relative of SHA-3.

A good cryptographic hash has four properties:

| Property | Plain English |
| :--- | :--- |
| **Deterministic** | The same input always gives the same hash |
| **Avalanche effect** | Change one character and the hash changes completely |
| **Preimage resistance** | Given a hash, you can't work backward to the input |
| **Collision resistance** | You can't find two different inputs with the same hash |

Run it yourself:

```bash
printf 'pro enough' | shasum -a 256
printf 'Pro enough' | shasum -a 256    # one capital letter
```
```text
<a 64-character hex digest>  -
<a completely different 64-character digest>  -
```

*(On Linux, `sha256sum` does the same job as `shasum -a 256`.)* Notice there's no pattern linking the two outputs. That unpredictability is what makes hashes useful.

#### What Hashes Are Used For
- **Integrity checks and commitments:** a published hash proves a file or a sealed prediction hasn't changed.
- **Linking data:** if record B contains the hash of record A, changing A breaks the link. That's the core of a blockchain (and of Git, which identifies every commit by a hash; *the Pro Enough Guide to Git & GitHub* goes deeper).
- **Puzzles:** "find an input whose hash starts with lots of zeros" has no shortcut except guessing. That's proof of work (Section 13).

> [!CAUTION]
> **Hashing is not encryption.** You can't "decrypt" a hash, and hashing a short or guessable input (like a 4-digit PIN) hides nothing, because an attacker can simply hash every possibility. Never use plain SHA-256 to store passwords; use a password-hashing function like Argon2 or bcrypt.

> **Try It Yourself (3 mins):** Hash a file, change one byte, and hash it again:
> ```bash
> echo "hello ledger" > /tmp/note.txt && shasum -a 256 /tmp/note.txt
> echo "hello ledgers" > /tmp/note.txt && shasum -a 256 /tmp/note.txt
> ```
> Count how many of the 64 hex characters stayed the same in the same position. On average it's about 4, which is pure chance.

---

### 6. Public/Private Keys and Digital Signatures

#### Why It Matters
In a cryptocurrency, "owning coins" means "being able to produce a valid signature." There's no username, no password reset, and no customer service. Your **private key** *is* your ownership.

#### The Idea: A Mailbox and a Wax Seal
**Public-key cryptography** gives you a matched pair of keys:
- A **private key**: a huge random number you keep secret.
- A **public key**: derived from the private key by one-way math. You can share it with the world.

For signatures, think of a wax seal. Only you own the signet ring (the private key), but everyone knows what your seal looks like (the public key). Anyone can check that a letter bears your seal, nobody can forge it, and if someone changes a word in the letter after sealing, the check fails.

Bitcoin and Ethereum both use **elliptic curve cryptography** on a curve called **secp256k1**. Bitcoin uses **ECDSA** signatures and, since the 2021 Taproot upgrade, **Schnorr** signatures too.

```mermaid
sequenceDiagram
    participant A as Alex (has private key)
    participant N as Network
    participant V as Any verifier
    A->>A: Hash the transaction
    A->>A: Sign the hash with private key
    A->>N: Broadcast transaction + signature + public key
    N->>V: Relay to every node
    V->>V: Verify signature with public key
    V-->>N: Valid: accept. Invalid: reject
```

#### Do It with OpenSSL

```bash
mkdir -p /tmp/sigdemo && cd /tmp/sigdemo
openssl ecparam -name secp256k1 -genkey -noout -out alex.key   # private key (secret!)
openssl ec -in alex.key -pubout -out alex.pub                  # public key (shareable)

echo "Pay Sam 5 coins" > tx.txt
openssl dgst -sha256 -sign alex.key -out tx.sig tx.txt         # sign
openssl dgst -sha256 -verify alex.pub -signature tx.sig tx.txt # verify
```
```text
Verified OK
```

Now play the attacker and change the amount:

```bash
echo "Pay Sam 500 coins" > tx.txt
openssl dgst -sha256 -verify alex.pub -signature tx.sig tx.txt
```
```text
Verification failure
```

That's the whole security model of a cryptocurrency transaction in four commands. The network doesn't need to know who Alex is. It only needs to check that the signature matches the public key that the coins are locked to, and that the message wasn't altered.

#### What Signatures Do and Don't Prove

| A valid signature proves... | It does **not** prove... |
| :--- | :--- |
| The holder of the private key approved this exact message | That the holder is who they claim to be |
| The message hasn't changed since signing | That the holder understood what they signed |
| | That the key wasn't stolen |

That last row is why phishing works so well in crypto: attackers don't break the math, they trick people into signing.

> [!WARNING]
> **Nonce handling matters.** Standard ECDSA needs a unique, secret per-signature number (nonce); wallets that reused or leaked it—often due to a weak random-number generator—have had their private keys recovered by attackers. Modern audited libraries avoid relying on live randomness by deriving the nonce deterministically from the private key and message hash (**RFC 6979**), which is one of many reasons to use well-audited wallet software instead of rolling your own.

> **Try It Yourself (5 mins):** Generate a second key pair called `sam.key`/`sam.pub`. Sign `tx.txt` with Alex's key, then try to verify it with Sam's public key. Explain in one sentence why it fails.

---

### 7. Merkle Trees: Proving One Item Without Showing Everything

#### Why It Matters
A Bitcoin block can hold thousands of transactions. A phone wallet can't download all of them just to check that one payment is included. **Merkle trees** solve that with a tiny proof, and they show up all over computing: Git, certificate transparency logs, file systems like ZFS and Btrfs, and peer-to-peer file sharing.

#### The Idea: A Tournament Bracket of Hashes
Hash every transaction. Pair the hashes up and hash each pair. Pair *those* and hash again. Keep going until one hash is left: the **Merkle root**. It's like a tournament bracket where every match result depends on both players.

```mermaid
flowchart TD
    R["Merkle root: H(H12 + H34)"] --> H12["H12 = H(H1 + H2)"]
    R --> H34["H34 = H(H3 + H4)"]
    H12 --> H1["H1 = hash(tx1)"]
    H12 --> H2["H2 = hash(tx2)"]
    H34 --> H3["H3 = hash(tx3)"]
    H34 --> H4["H4 = hash(tx4)"]
```

The block header stores only the root. To prove `tx3` is in the block, you need just `tx3`, `H4` and `H12`: hash `tx3`, combine it with `H4` to get `H34`, combine with `H12` to get the root, and compare. For a million transactions, that proof is about 20 hashes instead of a million transactions. That's what **SPV (Simplified Payment Verification)** wallets rely on, as described in the Bitcoin whitepaper.

#### Build One in Python

```python
# merkle.py
import hashlib

def h(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()

def merkle_root(items):
    if not items:
        raise ValueError("items must not be empty")
    level = [h(x.encode()) for x in items]
    while len(level) > 1:
        if len(level) % 2 == 1:          # odd count: duplicate the last hash (Bitcoin's rule)
            level.append(level[-1])
        level = [h(level[i] + level[i + 1]) for i in range(0, len(level), 2)]
    return level[0].hex()

txs = ["alex pays sam 1", "sam pays kim 2", "kim pays lee 3", "lee pays alex 4"]
print("root:", merkle_root(txs))
txs[2] = "kim pays lee 300"
print("root:", merkle_root(txs))
```
```text
$ python3 merkle.py
root: 01700dfdb3611a1351959540e432ccf16164eab37c3758d2d113f4d0215e14e3
root: 66d1ff092125fa76f04499c1436b9af8ab1a5a63cf9131768ede37df87bc117d
```

Change one transaction anywhere and the root changes. *(Real Bitcoin uses double SHA-256 and a specific byte order, but the shape is identical.)*

> [!NOTE]
> **Don't copy Bitcoin's exact tree rules into new systems.** Duplicating the last hash means `["tx1", "tx2", "tx3"]` and `["tx1", "tx2", "tx3", "tx3"]` produce the exact same root—a quirk that caused a real Bitcoin bug (CVE-2012-2459) requiring extra consensus checks. Using the same hash for leaves and internal nodes can also let a 64-byte leaf masquerade as an internal node. Modern Merkle trees (like Certificate Transparency, RFC 6962) avoid duplicating odd nodes and prefix leaves (`0x00`) differently from internal nodes (`0x01`).

> **Try It Yourself (10 mins):** Extend `merkle.py` with a function that returns the proof (the list of sibling hashes) for item 2, and a second function that verifies the proof against the root. You've just written the core of a light client.

---

### 8. Putting It Together: A Tamper-Evident Chain in 40 Lines

#### Why It Matters
Hashes, signatures and Merkle trees are ingredients. A blockchain is the recipe. Building a toy version makes the next part of the guide click, and shows you exactly why rewriting history is hard.

#### The Recipe
1. Group transactions into a **block**.
2. Put the **hash of the previous block** inside each new block. Now every block depends on every block before it.
3. Make adding a block **expensive** (proof of work) or **permissioned by stake** (proof of stake), so an attacker can't cheaply rebuild the chain.
4. Have thousands of independent computers **check every rule** and follow the valid chain with the most accumulated work (or the right stake votes).

Here's steps 1 to 3 in Python:

```python
# toychain.py
import hashlib, json, time

DIFFICULTY = 4  # number of leading zero hex digits required

def block_hash(block):
    return hashlib.sha256(json.dumps(block, sort_keys=True).encode()).hexdigest()

def mine(prev_hash, data):
    block = {"prev": prev_hash, "data": data, "time": int(time.time()), "nonce": 0}
    while not block_hash(block).startswith("0" * DIFFICULTY):
        block["nonce"] += 1
    return block

def valid(chain):
    for i, block in enumerate(chain):
        if not block_hash(block).startswith("0" * DIFFICULTY):
            return f"block {i} has no valid proof of work"
        if i > 0 and block["prev"] != block_hash(chain[i - 1]):
            return f"block {i} does not link to block {i - 1}"
    return "chain OK"

chain = [mine("0" * 64, "genesis")]
for data in ["alex pays sam 1", "sam pays kim 2", "kim pays lee 3"]:
    chain.append(mine(block_hash(chain[-1]), data))
    print(f"mined nonce={chain[-1]['nonce']:>6}  hash={block_hash(chain[-1])[:20]}...")

print(valid(chain))
chain[1]["data"] = "alex pays sam 1000"      # try to rewrite history
print(valid(chain))
```
```text
$ python3 toychain.py
mined nonce=  4776  hash=00003fd37fde483dcd3b...
mined nonce=148354  hash=0000c34509d3b30dcc1e...
mined nonce=  4260  hash=00003a584cb2057a2e52...
chain OK
block 1 has no valid proof of work
```

*(Your nonces will differ, because the timestamp changes.)* Editing block 1 broke its proof of work. If the attacker re-mines block 1, its hash changes, so block 2's `prev` link breaks, so they must re-mine block 2, and so on to the tip, all while honest miners keep adding new blocks. On a real network that means out-computing everyone else combined. That's the security argument in one paragraph.

#### What the Toy Leaves Out
Our chain has no signatures (anyone can write "alex pays sam"), no balances (Alex might not have the coin), no network and no rule for choosing between competing chains. Part 3 fills in every one of those gaps for Bitcoin.

> [!TIP]
> **Blockchain vs. a database:** A blockchain is a slow, expensive, append-only database whose superpower is that *nobody has to trust a single operator*. If your project has a trusted operator anyway (your company, your school), a normal database with good audit logs is almost always the better engineering choice. Being able to say that out loud is very Pro Enough.

> **Try It Yourself (5 mins):** Change `DIFFICULTY` to 5 and run the script again. Time it with `time python3 toychain.py`. Each extra zero multiplies the expected work by 16. Now you understand Bitcoin's difficulty knob.

---

## Part 3: Bitcoin in Depth

Bitcoin is the original cryptocurrency and still the simplest major design to study. Nearly every idea in later systems is a reaction to it, an extension of it, or an argument with it. We'll take it apart in the order the pieces depend on each other.

### 9. The Double-Spend Problem, the 2008 Whitepaper and Satoshi

#### Why It Matters
Digital information is easy to copy. If a coin is just a file, what stops you from sending the same file to two people? For decades the only answer was "a trusted central party keeps the ledger." Bitcoin was the first widely adopted system to solve this without one.

#### The Double-Spend Problem
Imagine Alex has one digital coin and sends it to Sam and, at the same moment, to Kim. Each of them sees a valid signature. Without a single agreed-upon order of events, both payments look legitimate. A bank solves it by being the one place that decides which came first. A decentralized system needs every participant to agree on the order of transactions, even though some participants may be lying.

Computer scientists call the general challenge the **Byzantine Generals Problem**: reaching agreement when some participants are traitors. Precursors such as DigiCash, Adam Back's **Hashcash** proof-of-work idea for fighting spam, b-money and bit gold each solved part of the puzzle.

#### The 90-Second Bitcoin Story
1. **October 31, 2008:** Someone using the name **Satoshi Nakamoto** posted a nine-page paper, *"Bitcoin: A Peer-to-Peer Electronic Cash System,"* to a cryptography mailing list, weeks after the collapse of Lehman Brothers.
2. **January 3, 2009:** Satoshi mined the first block, the **genesis block**, which embeds a newspaper headline about a bank bailout. Developers and historians read it as a timestamp and a statement of motive.
3. **2009 to 2010:** A small group of cryptographers and hobbyists ran the software. In May 2010, programmer Laszlo Hanyecz paid 10,000 bitcoin for two pizzas, now celebrated every May 22 as "Bitcoin Pizza Day."
4. **Around 2010 to 2011:** Satoshi handed off the project to other developers and went quiet. Satoshi's identity is still unknown, despite many claims and investigations.
5. **Since then:** Bitcoin has run continuously, upgraded through community-driven soft forks (SegWit in 2017, Taproot in 2021), and become a global, politically charged asset.

#### The Key Insight
Satoshi's trick was to combine existing pieces: digital signatures for ownership, a hash-linked chain of blocks for ordering, and **proof of work** to make adding blocks costly and to pick a winner when there's disagreement. Nodes follow the valid chain with the **most accumulated work**. To double-spend, an attacker would need to rewrite blocks faster than the rest of the network combined, which is what people mean by a **51% attack**.

> [!NOTE]
> **Read the original.** The Bitcoin whitepaper is short, readable and freely available at `bitcoin.org/bitcoin.pdf`. After Part 2 of this guide, you'll understand nearly all of it. It's one of the best returns on 45 minutes of reading in computing.

> **Try It Yourself (45 mins):** Read the whitepaper. For each of its sections, write one sentence connecting it to a section of this guide (for example, "Section 7, Reclaiming Disk Space, uses Merkle trees from Section 7 of this guide").

---

### 10. Blocks and the Chain

#### Why It Matters
When a block explorer shows you a block, you should know what every field means. When someone says "six confirmations," you should know why six.

#### Anatomy of a Block
A Bitcoin block has a small **header** (80 bytes) and a list of transactions. The header contains:

| Field | What It Is |
| :--- | :--- |
| **Version** | Signals which rules the miner supports |
| **Previous block hash** | The link that makes it a chain |
| **Merkle root** | Commits to every transaction in the block (Section 7) |
| **Timestamp** | Roughly when the block was mined |
| **Bits (target)** | How hard the proof of work must be (Section 13) |
| **Nonce** | The number miners change while searching for a valid hash |

The block's identity, its **block hash**, is the double SHA-256 of that header. The **height** is how many blocks come before it (the genesis block is height 0).

#### Block Size and Timing
Bitcoin targets one block about every **10 minutes**. Since SegWit, blocks are limited to 4 million **weight units**, typically 1 to 2 megabytes. Small, slow blocks are deliberate: they keep running a full node affordable.

#### Confirmations and Finality
A transaction in the newest block has **one confirmation**. Each block added on top adds another. Bitcoin's finality is **probabilistic**: two miners sometimes find blocks at nearly the same time, creating a brief fork, and one branch gets abandoned (its blocks become **stale**). The deeper your transaction is buried, the less likely it is to be reversed. Six confirmations (about an hour) is a long-standing convention for larger payments, but it's a rule of thumb, not a protocol rule.

> **Try It Yourself (5 mins):** Open a public block explorer such as `mempool.space` (it has mainnet, signet and testnet4 views; you don't need any account just to look). Click the latest block and find its height, its previous block hash, its Merkle root, its timestamp and its number of transactions. Then click the "previous block" link and confirm the hash matches.

---

### 11. The UTXO Model: Coins, Not Balances

#### Why It Matters
Bitcoin doesn't store "Alex has 0.5 BTC." It stores a set of unspent coins and who can spend each one. That's the **UTXO model**, and it explains change outputs, fees, privacy leaks and why wallets behave the way they do.

#### The Idea: Bills in a Wallet
Think of a physical wallet with a $20 and a $5 bill. To pay $12, you hand over the $20 and receive $8 in change. You can't tear the $20 in half. Bitcoin works the same way:
- A **transaction output** is a "bill": an amount plus a lock (a condition, usually "signed by the owner of this key").
- An unspent output is a **UTXO (Unspent Transaction Output)**.
- A transaction consumes one or more UTXOs as **inputs** and creates new outputs. Inputs are spent completely.
- Whatever is left over that you don't send back to yourself as **change** becomes the **fee** for the miner.

```mermaid
flowchart LR
    U1["UTXO A: 0.30 BTC (Alex)"] --> TX["Transaction"]
    U2["UTXO B: 0.25 BTC (Alex)"] --> TX
    TX --> O1["Output 1: 0.40 BTC to Sam"]
    TX --> O2["Output 2: 0.149 BTC change to Alex"]
    TX -.-> F["Fee: 0.001 BTC (inputs minus outputs)"]
```

Your wallet "balance" is just the sum of all UTXOs your keys can unlock. Every full node keeps the current **UTXO set** in a database, so it can check instantly whether an input exists and hasn't been spent.

#### Why This Design?
- **Simple validation:** a transaction is valid if every input exists in the UTXO set, every signature checks out, and outputs don't exceed inputs.
- **Parallelism:** independent UTXOs can be checked independently.
- **No double spends:** once a UTXO is spent in a block, it's removed from the set, and any other transaction trying to spend it is invalid.

The trade-off is that UTXOs are awkward for complex programs that need shared state (like a lending pool). Ethereum chose an **account model** instead (Section 18).

> [!CAUTION]
> **Forgetting change is a classic, expensive mistake.** If you hand-craft a raw transaction with a 1 BTC input and a 0.1 BTC output and forget the change output, the other 0.9 BTC becomes the miner's fee. Wallets handle change for you; raw tools do exactly what you say.

> **Try It Yourself (5 mins):** On a block explorer, open any transaction with two outputs. Guess which output is the payment and which is the change. (Hints people use: round numbers, address types that match the input, and which output is spent later. Chain analysis firms automate exactly these guesses, as Section 16 explains.)

---

### 12. Transactions, Script and Addresses

#### Why It Matters
Every output carries a tiny program that says who can spend it. Understanding that program explains multisig, timelocks, Lightning, address formats and why sending to the wrong network can lose money.

#### Bitcoin Script
Bitcoin locks outputs with **Script**, a deliberately limited stack-based language. It has no loops, so every script finishes quickly and predictably. A spend works like a lock and key:
- The output holds a **locking script** (historically `scriptPubKey`), such as "the spender must provide a public key that hashes to X and a valid signature for it."
- The spending input provides the **unlocking data** (a signature and public key, or, for SegWit, data in a separate **witness** section).
- Nodes run them together. If the result is "true," the spend is valid.

Script can express more than single signatures: **multisig** ("any 2 of these 3 keys"), **timelocks** ("not before block N" or "not until 30 days after confirmation") and **hash locks** ("whoever reveals the secret that hashes to H"). Those building blocks power Lightning (Section 17).

#### Address Formats
An address is a human-friendly encoding of a locking script. You'll see several kinds on mainnet:

| Prefix | Type | Introduced | Notes |
| :--- | :--- | :--- | :--- |
| `1...` | **P2PKH** (Pay to Public Key Hash), "legacy" | 2009 | Largest transactions, highest fees per payment |
| `3...` | **P2SH** (Pay to Script Hash) | 2012 | Often used for multisig and wrapped SegWit |
| `bc1q...` | **P2WPKH / P2WSH** (native SegWit, Bech32 encoding) | 2017 | Cheaper fees, error-detecting, case-insensitive |
| `bc1p...` | **P2TR** (Pay to Taproot, Bech32m encoding) | 2021 | Schnorr signatures; complex scripts can look like simple payments |

Testnets use different prefixes on purpose (`tb1...` for signet and testnet, `bcrt1...` for regtest), so you can't accidentally paste a test address into a mainnet wallet.

#### SegWit and Taproot in One Paragraph Each
**SegWit (Segregated Witness, 2017)** moved signature data into a separate "witness" structure. That fixed **transaction malleability** (third parties could tweak a transaction's ID before confirmation, which broke protocols built on top), effectively raised capacity by counting witness data at a discount, and made Lightning practical.

**Taproot (2021)** added Schnorr signatures and a way to hide complex spending conditions inside what looks like an ordinary single-key payment, unless the complex path is actually used. That's better for privacy and efficiency, especially for multisig.

> **Try It Yourself (5 mins):** On `mempool.space`, open a recent transaction and look at its inputs. Find one of each address type if you can. Which type makes up most of what you see? Older types are still around because coins can sit unspent for years.

---

### 13. Proof of Work, Mining and Difficulty Adjustment

#### Why It Matters
Proof of work is the most debated piece of Bitcoin: it's the source of its security and of its energy use. You should be able to explain both sides precisely.

#### What Miners Actually Do
A **miner** gathers pending transactions from the **mempool** (each node's waiting room for unconfirmed transactions), builds a candidate block, and then repeatedly hashes the block header while changing the nonce (and other fields), looking for a hash below the **target**. It's exactly our toy chain from Section 8, with vastly more zeros.

The first transaction in every block is the **coinbase transaction**, which pays the miner the **block subsidy** (newly created bitcoin) plus all the fees from the block's transactions. That reward is the incentive to secure the network honestly: a miner who cheats produces blocks every other node rejects, wasting the electricity spent.

Modern mining uses **ASICs** (Application-Specific Integrated Circuits) that do nothing but SHA-256, at enormous scale. Because finding a block is a lottery, most miners join **mining pools** that combine their hash power and split rewards, which smooths out income. (A side effect is that pool operators choose block contents, a centralization point the community watches.)

#### Difficulty Adjustment
More miners means blocks would come faster, so Bitcoin automatically adjusts. Every **2,016 blocks** (about two weeks), every node recalculates the target so that blocks keep averaging 10 minutes. If the last 2,016 blocks came too fast, mining gets harder; too slow, easier. The adjustment is capped at a factor of 4 per period. That simple feedback loop is why Bitcoin's issuance schedule is so predictable regardless of how much hardware joins or leaves.

#### Security in One Sentence
To rewrite recent history, an attacker needs more hash power than the honest network for as long as the attack lasts, and the cost of that hardware and electricity is what protects the ledger. Smaller proof-of-work coins that share a hashing algorithm with bigger ones have suffered real 51% attacks, because renting enough hash power to overpower them was affordable.

> **Try It Yourself (3 mins):** Look up "difficulty adjustment" on a mempool explorer. Find how many blocks remain until the next retarget and the estimated percentage change. Explain the estimate using the last two weeks' average block time.

---

### 14. Halvings, Supply and Fees

#### Why It Matters
Bitcoin's fixed issuance schedule is one of its most famous features and the root of a long-term engineering question: what pays for security when new coins run out?

#### The Issuance Schedule
The block subsidy started at 50 BTC per block and **halves every 210,000 blocks**, roughly every four years:

| Era | Approximate Date | Subsidy per Block |
| :--- | :--- | :--- |
| Launch | January 2009 | 50 BTC |
| 1st halving | November 2012 | 25 BTC |
| 2nd halving | July 2016 | 12.5 BTC |
| 3rd halving | May 2020 | 6.25 BTC |
| 4th halving | April 2024 | 3.125 BTC |
| 5th halving | Expected around 2028 | 1.5625 BTC |

Add up the series and total supply approaches, but never quite reaches, **21 million BTC**. New issuance shrinks toward zero around the year 2140. The smallest unit is a **satoshi** (sat): 0.00000001 BTC, so 1 BTC is 100 million sats.

A few honest notes:
- The cap is a rule in the software that nodes enforce. Changing it would require nearly everyone running nodes to accept a change most of them see as a betrayal of the system, which is why it's considered extremely unlikely, not impossible.
- Lost coins (Section 26) mean the *usable* supply is lower than the issued supply. Nobody knows exactly how much lower.
- People argue endlessly about whether fixed supply is good monetary policy. Economists mostly say a currency whose supply can't respond to demand makes a poor everyday currency; supporters say predictability is the point. You can hold either view and still understand the engineering.

#### Fees and the Fee Market
Blocks have limited space, so transactions compete for it. Fees are measured in **sats per virtual byte (sat/vB)**, because block space is what's scarce, not the amount being sent. Sending 0.001 BTC or 1,000 BTC costs the same if the transactions are the same size.

When the mempool is busy, low-fee transactions wait. Two tools rescue a stuck transaction (you'll use one in Section 29):
- **RBF (Replace-By-Fee):** broadcast a new version of the transaction that pays a higher fee. Modern Bitcoin Core relays replacements by default.
- **CPFP (Child Pays For Parent):** the recipient (or your change output) spends the stuck output with a high fee, so miners take both together.

#### The Security Budget Debate
Miners earn subsidy plus fees. As the subsidy halves, fees must eventually carry more of the load. Optimists expect fee demand to grow with use; skeptics worry security spending could fall too low. It's an open, genuinely interesting question, and a good one to have an informed opinion about.

> **Try It Yourself (5 mins):** Calculate how many BTC will ever be issued in era 5 (blocks 1,050,000 to 1,259,999). Then use a mempool explorer to find current fee estimates for "next block" versus "within an hour." Why might they differ so much on a busy day?

---

### 15. Nodes, Consensus and Forks

#### Why It Matters
"Decentralized" is a slogan until you know who actually enforces the rules. In Bitcoin, the answer is **nodes**, and anyone can run one. Forks are what happens when people disagree about the rules.

#### Who Does What

| Role | What It Does | Can It Change the Rules? |
| :--- | :--- | :--- |
| **Full node** | Downloads and verifies every block and transaction against the rules; relays data | Enforces rules; rejects anything invalid |
| **Pruned node** | A full node that verifies everything but discards old block data to save disk | Same as a full node |
| **Miner** | Orders transactions and produces blocks | Can only produce blocks nodes accept |
| **Light (SPV) wallet** | Checks headers and Merkle proofs; trusts others for full validation | No |
| **Developers** | Propose and write code | Only if people choose to run it |

The key insight: **miners can't make invalid blocks valid.** If a miner creates a block that pays itself 1,000 BTC, every full node rejects it, and the miner just burned electricity for nothing. That's why people say "run your own node": it means you verify the rules yourself instead of trusting someone else's word. Bitcoin Core is the most widely used node software.

#### Consensus: The Heaviest Valid Chain
Nodes follow the valid chain with the most cumulative proof of work. When two blocks appear at once, nodes temporarily see different tips; the next block decides, and the losing block becomes stale. Its transactions usually go back to the mempool and get confirmed again.

#### Soft Forks vs. Hard Forks

| | Soft Fork | Hard Fork |
| :--- | :--- | :--- |
| **What changes** | Rules get **tighter** (some previously valid things become invalid) | Rules get **looser or different** (some previously invalid things become valid) |
| **Old nodes** | Still accept new blocks | Reject new blocks |
| **Risk of a chain split** | Low if most miners and nodes adopt it | High if not everyone upgrades |
| **Bitcoin examples** | SegWit (2017), Taproot (2021) | The 2017 split that created **Bitcoin Cash** after a fight over block size |

The 2017 "block size war" is worth reading about as a case study in open-source governance. One side wanted bigger blocks for cheaper payments; the other wanted small blocks to keep nodes cheap and to scale with layers like Lightning. The disagreement couldn't be settled by code alone, so the chain split, and two communities went their separate ways.

> **Try It Yourself (5 mins):** Search the Bitcoin Core release notes (`bitcoincore.org/en/releases/`) for the latest major version. Skim the "Notable changes" section and find one change that affects node operators, and one that affects wallet users.

---

### 16. Privacy: Pseudonymity and Chain Analysis

#### Why It Matters
Many newcomers think Bitcoin is anonymous. It's closer to the opposite: it's a permanent, public record of every payment ever made. Understanding this protects you, and it explains how investigators trace stolen funds.

#### Pseudonymous, Not Anonymous
Addresses aren't labeled with names, so Bitcoin is **pseudonymous**: you're a string of characters, like a pen name. But the moment a pen name is linked to you (because you bought coins at an exchange that verified your ID, posted an address publicly, or shipped goods to your home), everything connected to it can be read by anyone, forever.

#### How Chain Analysis Works
Companies and investigators use public data plus a set of heuristics:
- **Common-input ownership:** if one transaction spends inputs from several addresses, they probably belong to the same wallet.
- **Change detection:** guessing which output is change (round amounts, matching address types, reuse patterns).
- **Address reuse:** the same address used repeatedly ties all those payments together.
- **Exchange tagging:** known exchange addresses link on-chain activity to verified identities.
- **Timing and network data:** when and where a transaction was first broadcast can leak information.

This is how authorities have traced and recovered funds in major hacks and ransomware cases, and why "crypto is perfect for crime" is less true than it sounds. Cash is far more private.

#### Privacy Hygiene (Legitimate and Practical)
- Use a **new address for every receipt.** Modern wallets do this automatically.
- Be aware that whatever you link to an exchange account is linked to your identity.
- Running your own node avoids leaking your addresses to someone else's server.
- Lightning payments (next section) don't put every payment on-chain.

Privacy is a legitimate need (salary, donations, personal safety). Coin-mixing services, though, have been shut down, sanctioned and prosecuted in several countries; this guide sticks to understanding privacy and tracing, not evasion.

> **Try It Yourself (5 mins):** On a block explorer, follow a single transaction forward three hops by clicking on spent outputs. At each hop, write down which heuristic would let an analyst guess "same owner." You've just done chain analysis by hand.

---

### 17. The Lightning Network: Payments Off the Chain

#### Why It Matters
Bitcoin's base layer handles a limited number of transactions per second, and fees rise when it's busy. The **Lightning Network** is the main approach for fast, low-fee payments on top of it, and it's a beautiful example of layering: using a slow, secure system to anchor a fast one.

#### The Idea: A Bar Tab
Instead of paying the bartender for every drink, you open a tab, run up drinks, and settle once at the end. Lightning does that with cryptography:
1. Two parties lock bitcoin into a 2-of-2 multisig output on-chain. That's a **payment channel**.
2. They then exchange signed, not-yet-broadcast transactions that update how the balance is split. These updates are instant and private.
3. Either side can close the channel at any time by broadcasting the latest state on-chain.
4. If one side tries to cheat by broadcasting an old state, the other side has a window to claim *all* the channel funds as a penalty. Services called **watchtowers** can watch for cheating on your behalf.

#### Routing Through Other People
You don't need a channel with everyone. Payments hop across channels using **HTLCs (Hashed Timelock Contracts)**: each hop can only claim the payment by revealing a secret, and the secret only comes from the final recipient. Either the whole route completes or the whole route unwinds.

```mermaid
sequenceDiagram
    participant A as Alex
    participant B as Bob (routing node)
    participant S as Sam
    S->>A: Invoice containing hash H of a secret
    A->>B: Pay if you show the secret for H (expires later)
    B->>S: Pay if you show the secret for H (expires sooner)
    S->>B: Reveals secret, claims payment
    B->>A: Reveals secret, claims payment
```

#### Trade-offs
Lightning suits small, frequent payments, but channels need **liquidity** in the right direction, nodes should stay online (or use a watchtower), and opening or closing a channel is an on-chain transaction. Many people use **custodial** Lightning wallets that hide the complexity and reintroduce a trusted party.

> **Try It Yourself (10 mins):** Read the summary page of the Lightning protocol specs (search "BOLT specifications lightning github"). Find the BOLT that defines invoices, then decode a sample testnet invoice with any online "lightning invoice decoder." Identify the amount, the payment hash and the expiry.

---

## Part 4: Ethereum, Smart Contracts and Tokens

If Bitcoin is a calculator purpose-built for one job, Ethereum is a shared computer that anyone can program and nobody can switch off. That flexibility created tokens, DeFi, NFTs and stablecoins on-chain, and it also created a whole new category of bugs. This part covers how it works.

### 18. Accounts, Smart Contracts and the EVM

#### Why It Matters
Most stablecoins, tokens and DeFi applications run on Ethereum or on chains that copied its design. Its execution model, the **EVM**, has become a de facto standard: learn it once and it transfers to dozens of networks.

#### The 90-Second Ethereum Story
Vitalik Buterin proposed Ethereum in a 2013 whitepaper, arguing that blockchains needed a general-purpose programming language rather than a new chain for every use case. The network launched in **July 2015**. Its native currency is **ether (ETH)**. Big milestones since: The DAO hack and resulting hard fork (2016, Section 33), the EIP-1559 fee overhaul (2021, Section 19), **The Merge** to proof of stake (2022, Section 20), and a steady series of upgrades focused on scaling through rollups (Section 21).

#### Accounts Instead of UTXOs
Ethereum uses an **account model**, more like a bank ledger than a wallet full of bills. There are two kinds of accounts:

| Account Type | Controlled By | Has Code? | Example |
| :--- | :--- | :--- | :--- |
| **Externally Owned Account (EOA)** | A private key | No | Your wallet address |
| **Contract account** | Its own code | Yes | A token, an exchange pool, an escrow |

Every account has a **balance** and a **nonce**: for an EOA, the nonce counts transactions sent (preventing replay attacks); for a contract account, which can't initiate transactions on its own, it counts how many child contracts that contract has created. Contract accounts also have **code** and **storage**. Addresses are 20 bytes, shown as `0x` plus 40 hex characters: an EOA's address is the last 20 bytes of the Keccak-256 hash of its public key, whereas a contract has no private or public key at all—its address is derived deterministically from the deployer's address and nonce (or a chosen salt). Mixed upper and lower case in an address is a checksum (EIP-55) that catches typos.

*(Since the 2025 Pectra upgrade, EIP-7702 also lets an EOA delegate to contract code—writing a persistent pointer into the account's code field that stays active across future transactions until you explicitly sign a new authorization to change it or clear it to the zero address. Wallets use this for batched transactions and sponsored fees, and scammers have abused it with phishing signatures that permanently wire a victim's EOA to a drainer contract (even across multiple chains if `chain_id` is `0`), so treat "upgrade your account" prompts with suspicion.)*

#### Smart Contracts
A **smart contract** is a program deployed to the blockchain. It's not smart and not legally a contract; think of it as a **vending machine**: put in the right input, and it does exactly what its code says, every time, for everyone. Once deployed, its code usually can't be changed (unless it was designed to be upgradable, which brings its own trust questions).

Contracts are mostly written in **Solidity** (C-like syntax, by far the most common) or **Vyper** (Python-like), then compiled to EVM bytecode. You'll write one in Section 31.

#### The EVM (Ethereum Virtual Machine)
The **EVM** is a stack-based virtual machine that every Ethereum node runs. When a transaction calls a contract, every node executes the same bytecode with the same inputs and must reach the same result. That's why the EVM is **deterministic**: no random numbers, no internet access, no reading the system clock beyond the block's timestamp. If a contract needs outside data, like a price, it must come from an **oracle** (Section 24).

Execution is **atomic**: if anything fails partway through, the whole transaction **reverts**, all state changes are undone, and the fees spent on computation are still paid. You'll see reverts constantly while developing; they're a safety feature.

> [!NOTE]
> **EVM-compatible chains:** Many networks run the EVM, including Ethereum's major layer 2 rollups and several independent chains. The same Solidity code, wallets and tools (like Foundry) work across them. That's why EVM skills travel well.

> **Try It Yourself (5 mins):** On `sepolia.etherscan.io`, open any recent block and click into a transaction that interacts with a contract (it'll show "To: Contract"). Find the input data, the gas used, the status (Success or Fail) and any logs. Don't worry about decoding everything yet.

---

### 19. Gas and Fees (EIP-1559)

#### Why It Matters
"Insufficient funds for gas" is the first error every Ethereum developer meets. Gas is also how the network prevents infinite loops and spam. Understanding it saves you money on mainnet and confusion on testnets.

#### Gas: Metered Computation
Every EVM operation costs a fixed amount of **gas**: adding two numbers is cheap, writing to storage is expensive. A simple ETH transfer costs 21,000 gas. A transaction sets a **gas limit** (the most it may use). If execution runs out of gas, it reverts, and you still pay for the gas used. Gas is the reason a buggy infinite loop can't freeze the network: it simply runs out of fuel.

Prices are quoted in **gwei**: one gwei is 0.000000001 ETH (10^-9). The smallest unit of ETH is the **wei** (10^-18 ETH).

#### How EIP-1559 Changed Fees
Since the **London upgrade (August 2021)**, every block has a protocol-set **base fee** per gas:
- The base fee goes **up** when the previous block was more than half full and **down** when it was less, by up to 12.5% per block. It's like surge pricing with a published formula.
- The base fee is **burned** (destroyed), not paid to anyone.
- Users add a **priority fee** (a tip) to the block proposer to get included faster.
- You set a **max fee per gas**. You pay `min(max fee, base fee + priority fee)` per gas and the rest is refunded.

```mermaid
flowchart LR
    U["You sign: gas limit, max fee, priority fee"] --> M["Mempool"]
    M --> P["Proposer includes tx in a block"]
    P --> BF["Base fee x gas used: burned"]
    P --> TP["Priority fee x gas used: to proposer"]
    P --> RF["Unused max fee: never charged"]
```

**Worked example:** A transfer uses 21,000 gas. The base fee is 10 gwei and you tip 1 gwei. You pay 21,000 x 11 gwei = 231,000 gwei = 0.000231 ETH; 210,000 gwei is burned and 21,000 gwei goes to the proposer. *(Numbers are illustrative.)*

#### Blobs: Cheaper Data for Rollups
The **Dencun upgrade (March 2024)** added **blobs** (EIP-4844), a separate, cheaper kind of data space with its own fee market, designed for layer 2 rollups to post their data. Later upgrades (Pectra in 2025 and Fusaka in December 2025) increased blob capacity further. This is the main reason fees on layer 2 networks dropped so sharply.

> **Try It Yourself (5 mins):** Install Foundry (Section 31 shows how) and ask a public Sepolia RPC endpoint for the current base fee:
> ```bash
> cast base-fee --rpc-url https://ethereum-sepolia-rpc.publicnode.com
> cast to-unit $(cast base-fee --rpc-url https://ethereum-sepolia-rpc.publicnode.com) gwei
> ```
> Public endpoints come and go; if this one doesn't answer, use any Sepolia RPC URL from your node provider or from the network's documentation.

---

### 20. The Merge, Proof of Stake, Validators and Slashing

#### Why It Matters
In September 2022 Ethereum swapped its consensus engine mid-flight, from proof of work to **proof of stake**, without stopping the network. It cut Ethereum's energy use by more than 99.9% and changed who secures the chain and how.

#### The Merge
Ethereum ran a separate proof-of-stake chain, the **Beacon Chain**, from December 2020. On **September 15, 2022**, the original execution chain "merged" into it. Today every Ethereum node is really two programs working together:
- An **execution client** (such as Geth, Nethermind, Besu, Erigon or Reth) runs the EVM and tracks accounts.
- A **consensus client** (such as Lighthouse, Prysm, Teku, Nimbus or Lodestar) handles proof of stake.

Having several independent client implementations, called **client diversity**, protects the network from a single software bug taking it down.

#### Proof of Stake in Plain English
Instead of burning electricity, **validators** lock up ETH as collateral (**stake**). Time is divided into **slots** of 12 seconds; 32 slots make an **epoch**. In each slot, one randomly chosen validator **proposes** a block and committees of other validators **attest** (vote) that it's valid. Validators earn rewards for doing their job and small penalties for being offline.

Running a validator traditionally required 32 ETH. The Pectra upgrade (May 2025) raised the maximum effective balance per validator to 2,048 ETH so large operators can consolidate, while 32 ETH remains the minimum for a full validator.

#### Finality
Unlike Bitcoin's probabilistic finality, Ethereum has **economic finality**: after about two epochs (roughly 13 minutes), once two-thirds of staked ETH has voted for a checkpoint, reverting it would require at least one-third of all stake to be destroyed by slashing. That's a very expensive attack.

#### Slashing
**Slashing** punishes provably malicious behavior, mainly:
- **Double proposing:** signing two different blocks for the same slot.
- **Double or surround voting:** signing contradictory attestations.

A slashed validator loses part of its stake (more if many validators are slashed around the same time, which punishes coordinated attacks) and is forcibly removed. In practice, most real slashings have come from operators accidentally running the same validator keys on two machines, so the number one operational rule is: **never run the same validator key in two places.**

People stake solo, through services, or through **liquid staking** protocols that issue a token for staked ETH; each adds trust and smart contract risk.

> **Try It Yourself (5 mins):** Open a beacon chain explorer such as `beaconcha.in` (it has a Hoodi view as well as mainnet). Find the current epoch, the current slot, and the proposer of the latest slot. Then find the explorer's page listing recent slashings and read the reason given for one.

---

### 21. Layer 2 Rollups: Optimistic vs. Zero-Knowledge

#### Why It Matters
Ethereum's roadmap bets on **rollups** to scale: do the execution elsewhere, cheaply, and use Ethereum for security. If you deploy an app today, odds are good you'll deploy it on a rollup.

#### The Idea: Do the Homework Elsewhere, Hand in the Answer
A **rollup** executes transactions off the main chain (layer 1) on its own chain (layer 2), bundles many of them together, and posts the compressed transaction data (or, for many ZK rollups, just the resulting state diffs) along with a state commitment back to Ethereum. With EIP-4844 blobs, Ethereum guarantees that data stays available long enough for anyone to download, reconstruct the state and challenge invalid updates—roughly 18 days before L1 nodes prune old blobs, while rollup nodes and archivers keep the full history. The two families differ in how they prove the result is correct.

| | Optimistic Rollups | ZK (Zero-Knowledge) Rollups |
| :--- | :--- | :--- |
| **How correctness is ensured** | Assumed valid unless someone submits a **fraud proof** during a challenge window | A **validity proof** (a zk-SNARK or zk-STARK) mathematically proves the new state is correct |
| **Withdrawal to L1** | Typically waits out a challenge window of about a week | As soon as the proof is verified (often hours) |
| **Main trade-off** | Simpler, very EVM-compatible; slow native withdrawals | Fast finality on L1; proofs are computationally heavy to generate |
| **Examples** | Arbitrum, Optimism, Base | zkSync, Starknet, Linea, Scroll |

```mermaid
flowchart LR
    U["Users send txs to L2"] --> SQ["Sequencer orders and executes"]
    SQ --> BT["Batch: compressed tx data"]
    BT --> L1["Posted to Ethereum L1 (blobs)"]
    SQ --> PR["Fraud-proof window or validity proof"]
    PR --> L1
```

#### Honest Caveats
- Most rollups still run a single **sequencer** operated by one company, which can censor or go down (though users can usually force transactions through L1). Many also have upgrade keys or **security councils** that could change the code. Independent trackers like **L2BEAT** rate each rollup's maturity and risks; it's worth checking before you trust one.
- Moving assets between chains requires a **bridge**, and bridges have been some of the most-hacked contracts in history (Section 33).

> [!TIP]
> **"Layer 2" isn't a marketing badge.** A true rollup inherits Ethereum's security because its data and proofs land on Ethereum. A sidechain or "validium" that keeps data elsewhere has different, usually weaker, guarantees. Ask: "If the operator vanishes tomorrow, can I still get my assets out using only Ethereum?"

> **Try It Yourself (10 mins):** Visit `l2beat.com`. Pick one optimistic rollup and one ZK rollup. For each, note its stage rating, whether it has a single sequencer, and how long withdrawals take. Write two sentences comparing their trust assumptions.

---

### 22. Other Designs in Brief: Solana, Privacy Coins and Other Consensus Approaches

#### Why It Matters
Bitcoin and Ethereum aren't the only designs, and the alternatives make different trade-offs on purpose. Knowing the main families lets you read any new project's documentation and quickly place it on the map.

#### The Blockchain Trilemma
People often describe a **trilemma** between **decentralization**, **security** and **scalability**: it's hard to maximize all three at once. Bitcoin leans hard toward decentralization and security. Ethereum adds programmability and scales through rollups. Other chains choose differently.

#### Solana: One Fast, Big Machine
Solana is a high-throughput layer 1 that keeps everything on one chain instead of rolling up to another. Its distinctive choices:
- **Proof of History:** a verifiable clock built from a continuous chain of hashes, which helps validators agree on time and order transactions.
- **Proof of stake** with a BFT-style voting layer.
- **Parallel execution:** transactions declare up front which accounts they'll touch, so non-conflicting ones run in parallel.
- Programs are usually written in **Rust**; *the Pro Enough Guide to Rust* is a good companion.

The trade-off is hardware: validators need powerful machines and fast networks, which raises the bar to participate. Solana has also had several network outages in its history, which it has worked to address with additional client software and engineering changes.

#### Privacy Coins
Some projects make privacy the default instead of an add-on:
- **Monero** hides senders with **ring signatures** (your signature is mixed in with decoys), hides recipients with **stealth addresses** (a fresh one-time address for each payment) and hides amounts with confidential transactions.
- **Zcash** uses **zk-SNARKs** so "shielded" transactions can be proven valid without revealing sender, recipient or amount. Shielding is optional, and many transactions have historically been transparent.

Privacy coins face more regulatory pressure, and some exchanges in some jurisdictions have delisted them. The cryptography (especially zero-knowledge proofs) is some of the most important in the field, with uses far beyond money.

#### Other Consensus Approaches

| Approach | Idea | Typical Trade-off |
| :--- | :--- | :--- |
| **Proof of Work** | Spend computation to propose blocks | Very robust, energy-intensive |
| **Proof of Stake** | Lock collateral to propose and vote | Efficient; rewards existing holders; complex |
| **BFT (Byzantine Fault Tolerant) consensus** | A known set of validators vote in rounds (Tendermint/CometBFT in the Cosmos ecosystem is a well-known example) | Instant finality; validator set size is limited |
| **Permissioned ledgers** | Only approved organizations run nodes (Hyperledger Fabric, bank networks) | Fast and private; you trust the members |

> **Try It Yourself (10 mins):** Pick any blockchain you've heard of that isn't covered here. In its official docs, find three facts: its consensus mechanism, its average block time, and whether it's EVM-compatible. Place it in the table above.

---

### 23. Tokens and NFTs: ERC-20 and ERC-721

#### Why It Matters
Most of what people call "crypto" isn't a blockchain's native coin at all; it's a **token**: an entry in a smart contract's storage. Stablecoins, governance tokens, game items and NFTs are all tokens. Knowing what a token actually is removes much of the mystique.

#### Native Coins vs. Tokens
- **Native coin:** built into the protocol and used to pay fees (BTC on Bitcoin, ETH on Ethereum).
- **Token:** a smart contract that keeps its own ledger, usually a mapping from address to balance. "Sending a token" is really calling that contract's `transfer` function.

Anyone can deploy a token in minutes. That's empowering for builders and is also why thousands of worthless and fraudulent tokens exist. A token's name and symbol prove nothing; only its **contract address** identifies it.

#### ERC-20: Fungible Tokens
**ERC-20** is the standard interface for **fungible** tokens (every unit is interchangeable, like dollars). Its core functions are:

| Function | What It Does |
| :--- | :--- |
| `balanceOf(owner)` | How many tokens an address holds |
| `transfer(to, amount)` | Send your tokens |
| `approve(spender, amount)` | Allow another address (often a contract) to spend up to `amount` of your tokens |
| `allowance(owner, spender)` | How much a spender is still allowed to spend |
| `transferFrom(from, to, amount)` | The spender moves tokens it was approved for |
| `totalSupply()` | Total tokens in existence |

Tokens also have `decimals` (commonly 18, though many dollar stablecoins use 6), so "1 token" is stored as 1 followed by that many zeros. *(Developer gotcha: not every popular token follows the spec strictly—Ethereum mainnet USDT, for instance, doesn't return a `bool` from `transfer` or `approve`, which breaks standard Solidity calls. In production contracts, use a safe wrapper library such as OpenZeppelin's `SafeERC20`.)*

> [!WARNING]
> **Approvals are the number one way people get drained.** `approve` lets a contract move your tokens later without asking again, and many tokens also support gasless off-chain **`permit`** signatures (EIP-2612) that grant an approval without sending a transaction first. Many apps request *unlimited* approvals for convenience. If you approve—or sign a `permit` for—a malicious contract (or a legitimate one that's later hacked), it can take everything you authorized. Review and revoke existing on-chain approvals with a tool like `revoke.cash` or your block explorer's token approval checker, and never sign a `permit` prompt you don't recognize.

#### ERC-721 and ERC-1155: Non-Fungible Tokens
An **NFT (Non-Fungible Token)** under **ERC-721** is a token where every unit has a unique ID and a single owner. `ownerOf(tokenId)` says who owns it. What does the token actually *represent*? Usually a link to **metadata** (a JSON file with a name, description and image URL). That metadata often lives off-chain, on a web server or on **IPFS**, so the NFT is a receipt pointing to something, not the image itself. **ERC-1155** lets one contract manage many token types, fungible and non-fungible, which games use for items.

Explained neutrally: NFTs are a general tool for proving ownership of a unique on-chain record. People use them for digital art and collectibles, tickets, game items and membership passes. They've also been the subject of a speculative boom and bust, wash trading and plenty of scams. The engineering is simple; the value questions are cultural and economic.

> **Try It Yourself (10 mins):** On `sepolia.etherscan.io`, search for any well-known testnet token (many stablecoin issuers publish Sepolia test versions in their docs). Open its contract page, click "Read Contract," and call `name`, `symbol`, `decimals` and `totalSupply`. You just queried a token with no wallet at all.

---

### 24. DeFi Concepts: AMMs, Lending, Liquidations and Oracles

#### Why It Matters
**DeFi (Decentralized Finance)** rebuilds financial services such as trading and lending as smart contracts. Whatever you think of it, it's a fascinating engineering case study in incentive design, and its failures are some of the most instructive in software.

#### Automated Market Makers (AMMs)
A traditional exchange matches buyers and sellers in an order book. An **AMM** replaces the order book with a pool of two tokens and a formula. The classic **constant product** formula, popularized by Uniswap, is:

```text
x * y = k
```

where `x` and `y` are the pool's reserves of each token. To buy token Y, you add X to the pool, and the contract gives you enough Y that the product stays at `k` (minus a small fee). The bigger your trade relative to the pool, the worse your price: that's **slippage**.

**Worked example:** A pool holds 100 X and 100 Y, so `k = 10,000`. You add 10 X. The pool now has 110 X, so it must keep `10,000 / 110 ≈ 90.91` Y and gives you about 9.09 Y. You got about 9.09 Y for 10 X, not 10, because your trade moved the price.

The people who deposit tokens into the pool are **liquidity providers (LPs)**. They earn trading fees but face **impermanent loss**: if prices move, they can end up worse off than if they'd just held the tokens.

#### Lending and Liquidations
DeFi lending protocols let users deposit collateral and borrow against it. Because there's no credit check and no court, loans are **overcollateralized**: for example, deposit $150 of one asset to borrow $100 of another. If the collateral's value falls below a threshold, anyone can **liquidate** the position: repay part of the debt and claim the collateral at a discount. Liquidation bots compete to do this within seconds. It's harsh, automatic and transparent.

#### Oracles
Smart contracts can't see the outside world. An **oracle** brings data on-chain, most often asset prices. Designs range from decentralized networks of reporters (Chainlink is the best known) to prices computed from on-chain trading activity. Oracles are a critical weak point: if an attacker can move the price an oracle reports, they can trigger bogus liquidations or borrow against inflated collateral (Section 33 covers oracle manipulation).

#### Flash Loans
A **flash loan** lets you borrow any amount with no collateral, provided you repay it in the *same transaction*; if you don't, the whole transaction reverts as if it never happened. It's a uniquely blockchain idea, possible only because of atomic execution. Flash loans are useful for arbitrage and refinancing, and they also give attackers huge temporary capital to exploit bugs.

> [!CAUTION]
> **High yields come from somewhere.** If a protocol pays a yield, ask where the money comes from: borrowers' interest, trading fees, newly minted tokens, or new depositors. If you can't find the answer, the answer might be "new depositors," which is the definition of a Ponzi scheme.

> **Try It Yourself (5 mins):** Using `x * y = k`, start with a pool of 1,000 X and 1,000 Y. Compute what you receive for trades of 1, 10, 100 and 500 X. Plot or tabulate the price per unit. That curve is slippage.

---

### 25. Stablecoins: Fiat-Backed, Crypto-Backed and Algorithmic

#### Why It Matters
Stablecoins are the most-used tokens in crypto by a wide margin. They're how many people actually move dollars on blockchains, and they're now the focus of major legislation in the US and EU. Their designs also include one of the most dramatic failures in financial history.

#### Three Designs

| Design | How the Peg Is Maintained | Examples | Main Risk |
| :--- | :--- | :--- | :--- |
| **Fiat-backed** | An issuer holds reserves (cash, short-term government debt) and redeems 1 token for 1 dollar | USDC, USDT, PYUSD | Reserve quality, transparency, the issuer freezing or failing, bank exposure |
| **Crypto-backed** | Users lock more than a dollar's worth of crypto to mint a dollar token; liquidations protect the peg | DAI and its successor USDS | Collateral crashes faster than liquidations can run; oracle and contract bugs |
| **Algorithmic** | Code expands or contracts supply, often against a sister token, with little or no hard collateral | TerraUSD (UST), before it collapsed | Death spiral when confidence breaks |

Fiat-backed issuers can usually **freeze** tokens at specific addresses (their contracts include that ability), which helps with stolen funds and sanctions, and also means you're trusting the issuer just as you trust a bank.

#### Reserves and Attestations
How do you know a fiat-backed stablecoin is really backed? Issuers publish reports from accounting firms. Learn the difference:
- An **attestation** checks the issuer's claims about reserves at a point in time.
- A full **audit** examines financial statements and controls more broadly over a period.

Ask what the reserves are (cash, Treasury bills, commercial paper, other crypto?), where they're held, and how often they're reported. US law now sets rules for this (Section 37).

#### Case Study: The TerraUSD Collapse (May 2022)
TerraUSD (UST) was an algorithmic stablecoin on the Terra blockchain. Its design let anyone swap 1 UST for $1 worth of the sister token **LUNA**, and vice versa, with arbitrageurs supposedly keeping the peg. A lending protocol on Terra called Anchor offered deposit yields of around 20% on UST, which drew in enormous demand.

In May 2022, large withdrawals and sales pushed UST below $1. Holders redeemed UST for LUNA and sold the LUNA, which minted ever more LUNA and crashed its price, which further undermined confidence in UST. Within days both tokens were nearly worthless, wiping out roughly $40 billion in market value and hurting many ordinary savers. The collapse spread to crypto lenders and funds, several of which went bankrupt in the following months. In December 2025, Terraform Labs co-founder Do Kwon was sentenced in a US federal court to 15 years in prison after pleading guilty to fraud charges.

```mermaid
flowchart TD
    A["UST slips below 1 dollar"] --> B["Holders redeem UST for newly minted LUNA"]
    B --> C["LUNA supply balloons"]
    C --> D["LUNA price falls"]
    D --> E["Less value backing UST, confidence drops"]
    E --> A
```

**The lesson:** a peg backed only by confidence in a second token is reflexive: it works until it suddenly doesn't. Extremely high, stable yields were a warning sign, not a feature.

> **Try It Yourself (10 mins):** Find the most recent reserve report published by any major fiat-backed stablecoin issuer. Identify the report type (attestation or audit), the date, the accounting firm and the asset categories in the reserves.

---

## Part 5: Keys, Wallets and a Testnet Lab

Time to get your hands dirty, with zero money at risk. Section 26 covers wallets and custody, the skill that matters most for anyone who ever touches a real coin. Sections 27 to 32 are one running lab: you'll set up a test wallet, get faucet coins, read transactions in a block explorer, run your own Bitcoin node, and write, test and deploy a smart contract to Sepolia.

### 26. Wallets and Custody: Seed Phrases, Hardware and Multisig

#### Why It Matters
More money has been lost in crypto to lost keys, stolen keys and failed custodians than to broken cryptography. A wallet doesn't hold coins; coins live on the blockchain. **A wallet holds keys.** Whoever has the keys has the coins.

#### Custodial vs. Self-Custody

| | Custodial | Self-Custody |
| :--- | :--- | :--- |
| **Who holds the keys** | A company (an exchange or app) | You |
| **Forgot your password?** | Reset it with support | No reset exists; the seed phrase is your only backup |
| **If the company fails or freezes accounts** | Your funds may be stuck or lost (Section 34) | Not affected |
| **If you get phished or lose your backup** | The company may help, depending on the case | Nobody can help |

The old slogan "not your keys, not your coins" captures one side. The other side is that self-custody makes *you* the security team. Neither is free of risk; they're different risks.

#### Seed Phrases (BIP-39)
Modern wallets generate one master secret and show it to you as a **seed phrase** (also called a recovery phrase or mnemonic) of **12 or 24 words** from a standard list of 2,048 words defined in **BIP-39**. The last word includes a checksum, so most typos are caught. From that seed, the wallet derives a whole tree of keys and addresses (**BIP-32** hierarchical deterministic wallets) along standard **derivation paths**, such as `m/84'/0'/0'/0/0` for a native SegWit Bitcoin address or `m/44'/60'/0'/0/0` for the first Ethereum account.

```mermaid
flowchart TD
    E["Random entropy (128 or 256 bits)"] --> W["12 or 24 words (BIP-39)"]
    W --> S["Seed (optional passphrase mixed in)"]
    S --> M["Master key (BIP-32)"]
    M --> BTC["m/84'/0'/0' : Bitcoin accounts"]
    M --> ETH["m/44'/60'/0' : Ethereum accounts"]
    BTC --> A1["Address 1, 2, 3..."]
    ETH --> A2["0x addresses..."]
```

Because the derivation is standard, the same words restore your wallet in any compatible wallet app. That's convenient, and it means **anyone who sees those words owns everything derived from them.** An optional **passphrase** (sometimes called the "25th word") creates a completely different set of wallets from the same words, adding protection if the words alone are found. Be careful with it, though: unlike the 12 or 24 words, a BIP-39 passphrase has **no checksum** and never says "wrong password." One typo or capitalization change silently opens a valid, empty wallet—and losing the passphrase locks you out permanently even if you still have the seed words—so back it up separately and test recovery before sending real funds.

**Seed phrase rules:**
- Write it on paper or stamp it in metal. Never in a photo, a cloud note, an email or a password manager you also use for everyday logins.
- Store it somewhere safe from fire, water and curious visitors; consider two locations.
- **No legitimate person or company will ever ask for it.** Not support, not a wallet "validation" site, not a giveaway.

#### Hardware Wallets
A **hardware wallet** is a small device that generates and keeps the private keys inside a secure chip and signs transactions internally. The computer only ever sees signed transactions. Its most important feature is the **screen**: always verify the address and amount on the device itself, because malware on your computer can change what your screen shows. Buy directly from the manufacturer, never second-hand.

#### Multisig
A **multisig** wallet requires several keys to sign, such as **2-of-3**: any two of three keys can move funds. Lose one key and you can still recover; one stolen key isn't enough to steal. Bitcoin does this natively in Script; on Ethereum it's done with a **smart contract wallet** such as Safe. Companies, DAOs and careful individuals use multisig to remove single points of failure, but signers still have to verify what they're signing (Section 34 covers a massive hack that defeated a multisig by tricking its signers' screens).

#### Address Formats and Network Mix-ups
Ethereum-style `0x` addresses look identical on Ethereum, its rollups and other EVM chains, so the address alone doesn't tell you the network. Sending on the wrong network is one of the most common ways people "lose" funds.

#### Key-Loss Stories, as Warnings
- A Welsh IT worker accidentally threw away a hard drive holding thousands of early bitcoins in 2013; years of attempts to search the landfill went nowhere in court.
- A programmer famously had a few guesses left on an encrypted USB drive holding thousands of bitcoins, having lost the password.
- In 2019 the founder of the Canadian exchange QuadrigaCX died, and customers were told he alone controlled the keys; investigators later found the exchange had been mismanaged for years. Users lost most of their money.

None of these were hacks. They were backup and custody failures.

> **Try It Yourself (10 mins):** Write a one-page "custody plan" for an imaginary wallet: where the seed phrase would live, who in your family would know how to find it, what happens if you're unavailable, and how you'd test recovery. Thinking through inheritance is something even experienced holders forget.

---

### 27. Lab Part 1: A Test Wallet and Faucet Coins

**The scenario:** You're joining a small team building a payments feature. Before you touch anything real, your lead asks you to prove you can create wallets, move test coins, read the chain, run a node and ship a tested contract, all on test networks. Sections 27 to 32 walk through that job.

```mermaid
flowchart LR
    W["27: Test wallet and faucet"] --> X["28: Block explorer"]
    X --> R["29: Bitcoin regtest node"]
    R --> G["30: Bitcoin signet"]
    G --> F["31: Write and test contract (Foundry)"]
    F --> D["32: Deploy to Sepolia and interact"]
```

#### Step 1: A Fresh Browser Wallet (Test Only)
1. Install a mainstream browser wallet that supports Ethereum testnets (MetaMask and Rabby are widely used). Install it from the official site or your browser's official extension store, and check the publisher name.
2. **Create a new wallet** with a new seed phrase. Label it in your head as "TEST ONLY." Write the phrase down anyway, to practice.
3. Turn on test networks (in most wallets, a "show test networks" setting) and switch to **Sepolia**.
4. Copy your `0x...` address.

> [!WARNING]
> **Never reuse this wallet for real funds, and never import a real seed phrase into a lab.** Test seeds end up in shell history, screenshots and notes. That's fine for play money and a disaster for real money.

#### Step 2: Get Faucet Coins
A **faucet** is a website that gives out free testnet coins. Search for "Sepolia faucet"; well-known options include the Google Cloud Web3 faucet and faucets run by node providers such as Alchemy. Expect limits: many faucets give a small amount per day, and some require a free account or proof that your address has some mainnet history (an anti-bot measure). If one is dry, try another. **Never pay for test coins** and never connect a wallet holding real funds to a faucet.

For Bitcoin, you'll mostly use regtest (Section 29), where you mine your own coins. Signet faucets exist too and come and go; search "signet faucet" and use whatever is currently working.

#### Step 3: Send a Transaction
Create a second account in the same wallet ("Account 2"). Send 0.01 Sepolia ETH from Account 1 to Account 2. Before you confirm, look at the wallet's fee screen: you'll see a network fee estimate built from the base fee and priority fee (Section 19). Confirm, then copy the transaction hash from the wallet's activity tab.

> **Try It Yourself (5 mins):** Send a second transaction and try to set the max fee very low in the wallet's advanced settings. Watch what happens to how long it takes. If it gets stuck, you'll fix it in Section 40.

---

### 28. Lab Part 2: Reading Transactions in a Block Explorer

#### Why It Matters
A **block explorer** is a search engine and viewer for a blockchain. It's the first tool you open when a payment "didn't arrive," a contract call failed, or someone claims they sent you something. Reading one fluently is a core professional skill.

#### Reading Your Ethereum Transaction
Paste your transaction hash into `sepolia.etherscan.io`. Here's what the main fields mean:

| Field | What to Check |
| :--- | :--- |
| **Status** | Success, Failed (reverted) or Pending |
| **From / To** | Sender and recipient (or contract) |
| **Value** | ETH sent with the transaction |
| **Transaction fee** | Gas used times effective gas price |
| **Gas fees** | Base fee, max fee and max priority fee, in gwei |
| **Nonce** | The sender's transaction counter (0 for their first) |
| **Input data** | `0x` for a plain transfer; encoded function call for contracts |

Click the sender's address to see its full history. Click the block number to see every other transaction in that block. Notice that you never logged in: everything is public.

#### Reading a Bitcoin Transaction
Open `mempool.space/signet` (or the testnet4 view) and click any transaction in a recent block. You'll see the UTXO model from Section 11 laid out visually: inputs on the left, outputs on the right, the fee in between, plus the size in **vbytes** and the fee rate in **sat/vB**. Click an output to follow where it went next.

> [!TIP]
> **Explorers are a convenience, not the truth.** An explorer is someone else's server reading the chain for you. For anything important, your own node (Section 29) is the source of truth. Also beware of fake explorer sites sent to "prove" a payment; type the explorer's URL yourself.

> **Try It Yourself (5 mins):** For your Sepolia transfer, calculate the fee yourself: gas used multiplied by the effective gas price in gwei, then convert to ETH (divide by 10^9). Does it match what the explorer shows?

---

### 29. Lab Part 3: Your Own Bitcoin Node in Regtest

#### Why It Matters
**Regtest** (regression test mode) gives you a private Bitcoin network on your laptop where *you* are the only miner. You can create blocks on demand, so you'll see coinbase maturity, the mempool, confirmations and fee bumping in minutes instead of hours.

#### Install Bitcoin Core
- **macOS:** `brew install bitcoin` (Homebrew's package of Bitcoin Core).
- **Linux or Windows (WSL2):** download from `bitcoincore.org`, then verify the download against the published `SHA256SUMS` file (and its signatures, if you want the full check) before extracting it.

Check it works:

```bash
bitcoind --version
```

#### Start a Private Network
Use a separate data directory so the lab never touches anything else:

```bash
mkdir -p ~/btc-lab
cat > ~/btc-lab/bitcoin.conf <<'CONF'
regtest=1
fallbackfee=0.0001
[regtest]
txindex=1
CONF
bitcoind -datadir=$HOME/btc-lab -daemonwait
alias bcli='bitcoin-cli -datadir=$HOME/btc-lab'
bcli getblockchaininfo | head -4
```
```text
{
  "chain": "regtest",
  "blocks": 0,
  "headers": 0,
```

*(`-daemonwait` runs `bitcoind` in the background and waits until its RPC server is ready before returning your prompt. `fallbackfee` gives the wallet a fee rate to use, because a brand-new regtest chain has no fee history to estimate from. `txindex` lets you look up any transaction by ID.)*

#### Make Two Wallets and Mine Some Coins

```bash
bcli createwallet alex
bcli createwallet sam
ALEX=$(bcli -rpcwallet=alex getnewaddress)
SAM=$(bcli -rpcwallet=sam getnewaddress)
echo $ALEX                                  # starts with bcrt1q: native SegWit on regtest
bcli generatetoaddress 101 $ALEX > /dev/null
bcli -rpcwallet=alex getbalance
```
```text
50.00000000
```

Why 101 blocks for 50 BTC? Each block paid Alex a 50 BTC subsidy, but **coinbase outputs can't be spent until 100 more blocks are on top of them** (coinbase maturity). After 101 blocks, only the first reward is spendable. *(Regtest uses a much faster halving schedule than mainnet, so the subsidy shrinks if you mine many more blocks.)*

#### Send, Watch the Mempool, Bump the Fee, Confirm
Send 1.5 BTC to Sam with a deliberately low fee rate of 1 sat/vB:

```bash
TX=$(bcli -rpcwallet=alex -named sendtoaddress address=$SAM amount=1.5 fee_rate=1)
bcli getrawmempool                          # it's waiting in the mempool
bcli -rpcwallet=sam getbalances             # shows up as untrusted_pending
```
```text
"untrusted_pending": 1.50000000,
```

Now pretend the network is busy and your transaction is stuck. Replace it with a higher-fee version using **RBF**:

```bash
bcli -rpcwallet=alex bumpfee $TX
```
```text
{
  "txid": "29c9bfbd...",
  "origfee": 0.00000141,
  "fee": 0.00001410,
```

The new transaction has a different ID and replaces the old one in the mempool. Mine a block to confirm it, then inspect it:

```bash
bcli generatetoaddress 1 $ALEX > /dev/null
bcli -rpcwallet=sam getbalance              # 1.50000000, confirmed
NEWTX=$(bcli -rpcwallet=sam listunspent | grep -m1 '"txid"' | cut -d'"' -f4)
bcli getrawtransaction $NEWTX 1 | less      # inputs (vin), outputs (vout), vsize
bcli getblock $(bcli getbestblockhash) | head -14
```

In the decoded transaction you'll find two outputs: 1.5 BTC to Sam and about 48.49 BTC of **change** back to Alex (Section 11). In the block header you'll recognize the Merkle root, the previous block hash, the nonce and the very easy regtest target from Section 10.

When you're done:

```bash
bcli stop
```

*(To start over from nothing, stop the node and delete the `~/btc-lab/regtest` folder.)*

> **Try It Yourself (10 mins):** Create a third wallet, `kim`. Have Sam pay Kim 0.5 BTC, mine a block, and use `bcli -rpcwallet=sam listunspent` before and after to see Sam's 1.5 BTC UTXO get consumed and a change UTXO appear. Then use `bcli -rpcwallet=sam listtransactions` to read the history.

---

### 30. Lab Part 4: Joining Signet

#### Why It Matters
Regtest is a sandbox with one player. **Signet** is a public test network shared with developers worldwide, where blocks arrive on a schedule (signed by designated signers instead of open mining) so it behaves predictably. It's the closest you can get to real Bitcoin without real money.

#### Run a Pruned Signet Node
Signet's chain is far smaller than mainnet's, but it still takes disk space and some time to sync. Pruning keeps only recent blocks:

```bash
mkdir -p ~/btc-signet
bitcoind -datadir=$HOME/btc-signet -signet -prune=1000 -daemonwait
alias scli='bitcoin-cli -datadir=$HOME/btc-signet -signet'
scli getblockchaininfo | grep -E '"chain"|"blocks"|"headers"|verificationprogress'
```

Wait until `blocks` catches up with `headers` (check every few minutes). Then:

```bash
scli createwallet lab
scli -rpcwallet=lab getnewaddress          # starts with tb1
```

Paste that address into a currently working signet faucet. When the coins arrive, find the transaction with `scli -rpcwallet=lab listtransactions`, and look up the same transaction ID on `mempool.space/signet`. You're now seeing the same transaction from two independent sources: your node and someone else's explorer.

> [!NOTE]
> **Be a good citizen.** Signet faucet coins are free but limited. Take a small amount, and when you're done, send leftovers back to the faucet's return address if it lists one. Stop the node with `scli stop` when you're finished.

> **Try It Yourself (5 mins):** Run `scli getpeerinfo | grep -c '"addr"'` to count your peers, then `scli getnetworkinfo | head -20`. You're now a full participant in a public Bitcoin network, verifying every rule yourself.

---

### 31. Lab Part 5: Write and Test an Escrow Contract with Foundry

#### Why It Matters
Smart contracts are unforgiving: once deployed, bugs can't simply be patched, and the code holds money. Professionals write tests first and run them constantly. **Foundry** is a fast, popular toolkit that lets you write those tests in Solidity itself.

#### The Contract We're Building
An **escrow** holds a payment until a deal is done, like a trusted friend holding the cash while you inspect a used bike:
- The **buyer** deploys the contract and deposits exactly the agreed price.
- The buyer (happy with the goods) or an **arbiter** (settling a dispute) can **release** the money to the seller.
- The seller (cancelling) or the arbiter can **refund** the buyer.
- Nobody else can touch it, and nothing can happen twice.

#### Install Foundry and Start a Project
On macOS, `brew install foundry` works. On Linux, WSL2 or macOS, the official installer is `foundryup`; follow the current instructions at `getfoundry.sh`, then run `foundryup`. Check the install and create a project:

```bash
forge --version
forge init escrow-lab
cd escrow-lab
rm src/Counter.sol test/Counter.t.sol script/Counter.s.sol   # remove the template (skip any that don't exist)
```

`forge init` creates `src/` for contracts, `test/` for tests, `script/` for deployment scripts, and installs the `forge-std` testing library in `lib/`.

#### The Contract: `src/SimpleEscrow.sol`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

/// @title SimpleEscrow: a buyer locks payment until the deal is done.
/// @notice Teaching example for testnets only. Not audited.
contract SimpleEscrow {
    enum State { AwaitingDeposit, Funded, Released, Refunded }

    address public immutable buyer;
    address public immutable seller;
    address public immutable arbiter;
    uint256 public immutable price;
    State public state;

    event Deposited(address indexed buyer, uint256 amount);
    event Released(address indexed seller, uint256 amount);
    event Refunded(address indexed buyer, uint256 amount);

    error ZeroAddress();
    error NotAuthorized(address caller);
    error WrongState(State expected, State actual);
    error WrongAmount(uint256 expected, uint256 sent);
    error TransferFailed();

    constructor(address seller_, address arbiter_, uint256 price_) {
        if (seller_ == address(0) || arbiter_ == address(0)) revert ZeroAddress();
        buyer = msg.sender;
        seller = seller_;
        arbiter = arbiter_;
        price = price_;
    }

    modifier inState(State expected) {
        if (state != expected) revert WrongState(expected, state);
        _;
    }

    /// Buyer pays exactly `price` into the contract.
    function deposit() external payable inState(State.AwaitingDeposit) {
        if (msg.sender != buyer) revert NotAuthorized(msg.sender);
        if (msg.value != price) revert WrongAmount(price, msg.value);
        state = State.Funded;
        emit Deposited(msg.sender, msg.value);
    }

    /// Buyer (happy) or arbiter (settling a dispute) sends the money to the seller.
    function release() external inState(State.Funded) {
        if (msg.sender != buyer && msg.sender != arbiter) revert NotAuthorized(msg.sender);
        state = State.Released;                       // effects first...
        uint256 amount = address(this).balance;
        emit Released(seller, amount);
        (bool ok, ) = seller.call{value: amount}(""); // interaction last
        if (!ok) revert TransferFailed();
    }

    /// Seller (cancelling) or arbiter (settling a dispute) returns the money to the buyer.
    function refund() external inState(State.Funded) {
        if (msg.sender != seller && msg.sender != arbiter) revert NotAuthorized(msg.sender);
        state = State.Refunded;
        uint256 amount = address(this).balance;
        emit Refunded(buyer, amount);
        (bool ok, ) = buyer.call{value: amount}("");
        if (!ok) revert TransferFailed();
    }
}
```

A few things to notice:
- **Custom errors** (`error WrongAmount(...)`) are cheaper than revert strings and tell callers exactly what went wrong.
- `immutable` values are fixed at deployment and can never change.
- The **state machine** (`AwaitingDeposit` to `Funded` to `Released` or `Refunded`) is what makes "nothing can happen twice" true.
- In `release` and `refund`, the state changes **before** the ether is sent. That's the **checks-effects-interactions** pattern, the standard defense against reentrancy (Section 33). If the recipient tried to call back in, `inState` would reject it.
- **What a production escrow would add:** `release` and `refund` *push* ETH directly to the recipient, so if `seller` or `buyer` is a contract that rejects ETH, the call reverts; production contracts usually record a credit and use a **pull-payment** (`withdraw()`) function instead. A real contract would also reject `price_ == 0` or duplicate roles (like `arbiter == buyer`) and plan for what happens if the arbiter loses their key.

#### The Tests: `test/SimpleEscrow.t.sol`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Test} from "forge-std/Test.sol";
import {SimpleEscrow} from "../src/SimpleEscrow.sol";

contract SimpleEscrowTest is Test {
    SimpleEscrow escrow;
    address buyer = makeAddr("buyer");
    address seller = makeAddr("seller");
    address arbiter = makeAddr("arbiter");
    address stranger = makeAddr("stranger");
    uint256 constant PRICE = 1 ether;

    function setUp() public {
        vm.prank(buyer);
        escrow = new SimpleEscrow(seller, arbiter, PRICE);
        vm.deal(buyer, 10 ether);
    }

    function _fund() internal {
        vm.prank(buyer);
        escrow.deposit{value: PRICE}();
    }

    function test_DepositThenRelease() public {
        _fund();
        assertEq(address(escrow).balance, PRICE);

        vm.prank(buyer);
        escrow.release();

        assertEq(seller.balance, PRICE);
        assertEq(address(escrow).balance, 0);
        assertEq(uint8(escrow.state()), uint8(SimpleEscrow.State.Released));
    }

    function test_ArbiterCanRefund() public {
        _fund();
        vm.prank(arbiter);
        escrow.refund();
        assertEq(buyer.balance, 10 ether);
        assertEq(uint8(escrow.state()), uint8(SimpleEscrow.State.Refunded));
    }

    function test_RevertWhen_WrongAmount() public {
        vm.prank(buyer);
        vm.expectRevert(
            abi.encodeWithSelector(SimpleEscrow.WrongAmount.selector, PRICE, 0.5 ether)
        );
        escrow.deposit{value: 0.5 ether}();
    }

    function test_RevertWhen_StrangerReleases() public {
        _fund();
        vm.prank(stranger);
        vm.expectRevert(
            abi.encodeWithSelector(SimpleEscrow.NotAuthorized.selector, stranger)
        );
        escrow.release();
    }

    function test_RevertWhen_ReleasedTwice() public {
        _fund();
        vm.prank(buyer);
        escrow.release();

        vm.prank(buyer);
        vm.expectRevert(
            abi.encodeWithSelector(
                SimpleEscrow.WrongState.selector, SimpleEscrow.State.Funded, SimpleEscrow.State.Released
            )
        );
        escrow.release();
    }

    function test_EmitsDeposited() public {
        vm.expectEmit(true, false, false, true);
        emit SimpleEscrow.Deposited(buyer, PRICE);
        _fund();
    }

    function testFuzz_OnlyExactPriceAccepted(uint96 amount) public {
        vm.assume(amount != PRICE);
        vm.deal(buyer, amount);
        vm.prank(buyer);
        vm.expectRevert(
            abi.encodeWithSelector(SimpleEscrow.WrongAmount.selector, PRICE, uint256(amount))
        );
        escrow.deposit{value: amount}();
    }
}
```

Foundry's **cheatcodes** (the `vm.` calls) control the test world: `vm.prank` makes the next call come from a chosen address, `vm.deal` sets a balance, and `vm.expectRevert` asserts that the next call fails with an exact error. `makeAddr` creates labeled test addresses. The `testFuzz_` function is a **fuzz test**: Foundry runs it with hundreds of random amounts to make sure only the exact price is ever accepted.

#### Build and Run

```bash
forge build
forge test
```
```text
Ran 7 tests for test/SimpleEscrow.t.sol:SimpleEscrowTest
[PASS] testFuzz_OnlyExactPriceAccepted(uint96) (runs: 256, μ: 43526, ~: 43710)
[PASS] test_ArbiterCanRefund() (gas: 106946)
[PASS] test_DepositThenRelease() (gas: 132728)
[PASS] test_EmitsDeposited() (gas: 64868)
[PASS] test_RevertWhen_ReleasedTwice() (gas: 152936)
[PASS] test_RevertWhen_StrangerReleases() (gas: 90549)
[PASS] test_RevertWhen_WrongAmount() (gas: 42107)
Suite result: ok. 7 passed; 0 failed; 0 skipped
```

Useful variations: `forge test -vvvv` prints a full call trace for failures, `forge test --match-test Refund` runs only matching tests, `forge coverage` shows which lines your tests exercise, and `forge test --gas-report` shows each function's gas cost. Recent Foundry versions also run a built-in linter during `forge build`; read its warnings, they're usually right.

> [!TIP]
> **Break it on purpose.** The best way to trust a test is to watch it fail. Move `state = State.Released;` below the `call` in `release`, or delete the `msg.sender` check in `refund`, and run `forge test` again. Which tests catch it? If none do, you've found a missing test.

> **Try It Yourself (10 mins):** Add a test `test_RevertWhen_SellerReleases` proving the seller can't release funds to themselves. Then add a `deadline` to the constructor and a `reclaim()` function that lets the buyer take the money back if the deadline passes while still `Funded`. Use `vm.warp(block.timestamp + 8 days)` to time-travel in the test. *(Bonus threat-model question: once you add `reclaim()`, what stops a dishonest buyer from receiving the bike, staying silent until the deadline passes, and taking their ETH back too? Note how a seller-triggered `dispute()` freeze before the deadline would change the game.)*

---

### 32. Lab Part 6: Deploy to Sepolia and Interact with `cast`

#### Why It Matters
Deploying is where mistakes start costing gas and leaking keys. Doing it right on a testnet (a local rehearsal first, keys in an encrypted keystore, scripted deployment) builds the habits you'll want on mainnet.

#### Step 1: Rehearse Locally on Anvil
**Anvil** is Foundry's local Ethereum node. In a second terminal, run `anvil`. It prints ten funded accounts with their private keys; those keys are publicly known test keys, so they're only for local use. Rehearse the deployment there first (Step 3 shows the script), passing `--rpc-url http://127.0.0.1:8545` and the first Anvil key. If it works locally, it'll almost certainly work on Sepolia.

#### Step 2: Keys in an Encrypted Keystore, Not in Files
Never paste a private key into a script, `.env` file or Git repo. Foundry has an encrypted keystore:

```bash
cast wallet new                        # prints a new test address and key; do this twice
cast wallet import deployer --interactive   # paste your TEST wallet's key, set a password
cast wallet list
cast wallet address --account deployer
```

Use the two addresses from `cast wallet new` as the **seller** and **arbiter**. Your `deployer` account will be the **buyer**, so fund it from a faucet (or send some Sepolia ETH from your browser wallet's test account).

#### Step 3: A Deployment Script: `script/DeployEscrow.s.sol`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Script, console} from "forge-std/Script.sol";
import {SimpleEscrow} from "../src/SimpleEscrow.sol";

contract DeployEscrow is Script {
    function run() external returns (SimpleEscrow escrow) {
        address seller = vm.envAddress("SELLER");
        address arbiter = vm.envAddress("ARBITER");

        vm.startBroadcast();                       // the --account you pass becomes the buyer
        escrow = new SimpleEscrow(seller, arbiter, 0.001 ether);
        vm.stopBroadcast();

        console.log("SimpleEscrow deployed at", address(escrow));
    }
}
```

Set your RPC URL (from a node provider account, or a public Sepolia endpoint) and the two addresses, then simulate, then broadcast:

```bash
export SEPOLIA_RPC_URL=https://ethereum-sepolia-rpc.publicnode.com   # or your provider's URL
export SELLER=0x...      # from cast wallet new
export ARBITER=0x...     # from cast wallet new
BUYER=$(cast wallet address --account deployer)

# Dry run: simulates, sends nothing
forge script script/DeployEscrow.s.sol --rpc-url $SEPOLIA_RPC_URL --account deployer --sender $BUYER

# Real deployment to Sepolia
forge script script/DeployEscrow.s.sol --rpc-url $SEPOLIA_RPC_URL --account deployer --sender $BUYER --broadcast
```
```text
  SimpleEscrow deployed at 0x5FbDB2315678afecb367f032d93F642f64180aa3
ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

*(Your address will differ. Without `--broadcast`, Foundry only simulates. For a one-off deployment, `forge create src/SimpleEscrow.sol:SimpleEscrow --rpc-url $SEPOLIA_RPC_URL --account deployer --broadcast --constructor-args $SELLER $ARBITER 1000000000000000` also works; keep `--constructor-args` last, because it swallows everything after it.)*

#### Step 4: Talk to Your Contract
`cast call` reads (free, no transaction); `cast send` writes (a signed transaction that costs gas):

```bash
export ESCROW=0x...                                  # your deployed address
export ETH_RPC_URL=$SEPOLIA_RPC_URL                  # cast uses this by default

cast call $ESCROW "state()(uint8)"                   # 0 = AwaitingDeposit
cast call $ESCROW "price()(uint256)"                 # 1000000000000000 (0.001 ETH)

cast send $ESCROW "deposit()" --value 0.0005ether --account deployer   # wrong amount
```
```text
Error: Failed to estimate gas: ... execution reverted: ... WrongAmount(1000000000000000 [1e15], 500000000000000 [5e14])
```

The revert happened during gas estimation, so no transaction was sent and no gas was spent. `cast` even decoded your custom error. Now do it right:

```bash
cast send $ESCROW "deposit()" --value 0.001ether --account deployer
cast call $ESCROW "state()(uint8)"                   # 1 = Funded
cast balance $ESCROW --ether                         # 0.001000000000000000
cast send $ESCROW "release()" --account deployer
cast balance $SELLER --ether                         # the seller got paid
```

Paste the escrow address into `sepolia.etherscan.io`. You'll see the deployment, the deposit, the release, and the `Deposited` and `Released` events in the logs. Anyone in the world can audit this deal.

#### Optional: Verify the Source Code
Verifying publishes your Solidity source on the explorer so others can read it and the explorer can decode calls. With an Etherscan API key, `forge verify-contract` does it (see `forge verify-contract --help` for the current flags), or add `--verify` to the `forge script` command.

#### The Whole Picture

| Problem | Tool | Section |
| :--- | :--- | :--- |
| "Did my payment confirm?" | Block explorer, or your own node | 28, 29 |
| "Does my contract do what I think?" | `forge test`, fuzzing, `-vvvv` traces | 31 |
| "Deploy without leaking keys" | `cast wallet import`, `--account`, `forge script` | 32 |
| "Read or poke a live contract" | `cast call`, `cast send` | 32 |

> **Try It Yourself (10 mins):** Deploy a second escrow, deposit, and this time have the **arbiter** call `refund`. You'll need to import the arbiter's test key as another keystore account and fund it with a little Sepolia ETH for gas. Then find both transactions on Etherscan and compare who paid the gas.

---

## Part 6: The Real World

You can now build and inspect the machinery. This part covers what happens when it meets people, money, law and the planet, and ends with what to do when something breaks.

### 33. Smart Contract Security: Famous Bugs and How Audits Work

#### Why It Matters
A smart contract is a public program holding money that anyone can call, forever. Attackers read your code more carefully than your users do. Every bug class below has cost real people hundreds of millions of dollars.

#### Reentrancy: The DAO (2016)
The DAO was an early Ethereum investment fund run by a contract. Its withdraw function sent ether *before* updating the user's balance. An attacker's contract received the ether, and in its receive function, called withdraw again, and again, draining about 3.6 million ETH into a child contract. The community chose to hard-fork Ethereum to return the funds; a minority who rejected the fork kept the original chain, now **Ethereum Classic**. The defense is exactly what your escrow does: **update state before external calls** (checks-effects-interactions), and use a reentrancy guard where needed.

#### Access-Control Bugs
Functions that should be restricted but aren't. In 2017 a widely used multisig wallet library had an initialization function anyone could call; someone became its owner and accidentally destroyed it, freezing funds in every wallet that depended on it. Always ask of every function: **who should be allowed to call this, and does the code enforce it?** Your escrow's `NotAuthorized` checks and tests answer that question.

#### Oracle Manipulation
If a lending protocol reads a price from a single thin trading pool, an attacker can use a flash loan to push that price, borrow against inflated collateral or trigger bogus liquidations, and repay the loan in the same transaction. The 2022 attack on Mango Markets, where a trader pumped the price of a thinly traded token to borrow far more than it was worth, is a well-known example. Defenses: robust oracle networks, time-weighted average prices and sanity limits.

#### Bridge Hacks
**Bridges** lock assets on one chain and issue representations on another, so they hold huge pools of value behind complex code and key setups:
- **Ronin (2022):** attackers obtained enough validator keys (5 of 9) to approve fake withdrawals of over $600 million; US authorities attributed it to North Korea's Lazarus Group.
- **Wormhole (2022):** a signature-verification bug let an attacker mint about 120,000 wrapped ETH that wasn't backed.
- **Nomad (2022):** a faulty update made almost any message look valid, and hundreds of copycats drained the bridge by replaying the first attacker's transaction.

#### Audits and Defense in Depth
An **audit** is an expert review of code before (and sometimes after) launch. It reduces risk; it doesn't eliminate it. Serious teams layer defenses:
1. Good tests, including fuzz and invariant tests (Section 31).
2. Static analysis tools such as **Slither**.
3. One or more independent audits, and publishing the reports.
4. **Bug bounties** (platforms like Immunefi) that pay researchers to report flaws responsibly.
5. Limits, pause switches and monitoring, with clear rules about who controls them.

> **Try It Yourself (15 mins):** Write a deliberately vulnerable `Bank` contract whose `withdraw` sends ether before setting the balance to zero, plus an `Attacker` contract that re-enters it, and a Foundry test that proves the drain on your local machine. Then fix it and watch the test fail. Keep it local; this is how auditors learn.

---

### 34. Exchanges, On/Off Ramps, KYC/AML and the FTX Lesson

#### Why It Matters
Most people first touch crypto through a **centralized exchange**. Understanding what an exchange account really is (an IOU, not coins on a blockchain) is the single most important custody lesson in this guide.

#### On-Ramps and Off-Ramps
An **on-ramp** turns bank money into crypto; an **off-ramp** does the reverse. Centralized exchanges are the main ramps, along with payment apps and brokerages. **Decentralized exchanges (DEXs)** such as AMMs (Section 24) swap tokens on-chain but generally don't touch bank money.

#### KYC and AML
Regulated exchanges must follow **KYC (Know Your Customer)** and **AML (Anti-Money Laundering)** rules: verify your identity, monitor transactions, and report suspicious activity. Crypto service providers also face the **Travel Rule**, which requires sharing sender and recipient information on transfers above certain thresholds, as banks do for wires. That's why exchanges ask for ID, and it's why exchange activity is linked to your identity (Section 16).

#### The Exchange Ledger
When you "buy bitcoin" on an exchange, you usually get a number in the exchange's private database. The exchange holds the actual coins in its own wallets, often pooled with everyone else's. You're trusting it to hold enough assets, not to lend them out recklessly, and to let you withdraw. Some exchanges publish **proof of reserves** (often a Merkle tree of customer balances, Section 7, plus proof of wallet holdings); that helps, but without proof of liabilities and an audit it doesn't show solvency.

#### Case Study: FTX (November 2022)
FTX was one of the largest crypto exchanges, with a polished brand and celebrity marketing. In November 2022, a report raised questions about the balance sheet of Alameda Research, a trading firm also controlled by FTX's founder, Sam Bankman-Fried. Customers rushed to withdraw. FTX couldn't pay, because customer deposits had been used by Alameda, and FTX filed for bankruptcy within days. In November 2023 a federal jury convicted Bankman-Fried of fraud and conspiracy, and in March 2024 he was sentenced to 25 years in prison. Bankruptcy administrators later began repaying customers through the court process.

**The custody lessons:**
- An exchange balance is a claim on a company; it's only as safe as the company's honesty and controls.
- Fame, sponsorships and investor backing are not audits.
- "Withdrawals paused" is a red flag worth acting on immediately.
- Earlier failures (Mt. Gox in 2014, QuadrigaCX in 2019) taught the same lesson. Large losses have also come from exchange hacks, such as the February 2025 theft of about $1.5 billion from Bybit after attackers compromised the interface its multisig signers used, so they approved a malicious transaction they couldn't see.

> **Try It Yourself (5 mins):** Pick any large exchange and find its proof-of-reserves page, if it has one. Write down what it proves (assets? liabilities? both?), who checked it, and the date.

---

### 35. Scams and How to Spot Them

#### Why It Matters
Irreversible payments plus pseudonymous recipients plus hype make crypto a scammer's paradise. Law enforcement agencies, including the FBI's Internet Crime Complaint Center, consistently report investment fraud involving cryptocurrency as one of the costliest kinds of online fraud. Learning the patterns protects you and the people you love.

#### The Usual Suspects

| Scam | How It Works | Tell-Tale Sign |
| :--- | :--- | :--- |
| **Pig butchering** | A stranger builds a friendship or romance over weeks, then introduces a "can't-lose" trading platform; small early withdrawals work, then everything is gone | A new online friend who steers you to an investment app |
| **Rug pull** | Developers launch a token, attract money, then drain liquidity or dump their holdings | Anonymous team, locked-for-you-not-them liquidity, hype over substance |
| **Fake support** | "Support agents" on social media or Discord ask for your seed phrase or have you "validate" your wallet | Anyone asking for a seed phrase, ever |
| **Phishing approvals** | A lookalike site asks you to sign a token approval or a "permit" signature that hands over your tokens | Urgent mints, airdrops or "claim now" links; signatures you can't read |
| **Address poisoning** | Scammers send tiny transfers from an address that looks like one you use, hoping you copy it from your history | Always verify the *whole* address, not just the start and end |
| **Pump-and-dump** | Promoters hype a small token, then sell into the buying | Coordinated "next 100x" posts and countdowns |
| **Too-good-to-be-true yield** | Fixed high returns paid from new deposits | Guaranteed returns; vague sources of yield; pressure to recruit |
| **Fake apps and giveaways** | Impostor wallet apps; "send 1, get 2 back" livestreams using deepfaked celebrities | Nobody legitimate doubles your money |

#### Five Rules That Stop Almost All of Them
1. **Never share a seed phrase or private key.** No exceptions exist.
2. **Slow down.** Urgency is the scammer's main tool. A real opportunity survives a day of thinking.
3. **Verify independently.** Type URLs yourself; don't trust links in messages, ads or search results.
4. **Read what you sign** and refuse what you can't understand.
5. **Talk to someone.** Scams thrive on secrecy. If you're told not to tell anyone, that's your answer.

If you're scammed, report it (in the US, to the FBI's IC3 at `ic3.gov`, and to the FTC) and beware of "recovery services" that promise to get your money back for a fee; they're very often a second scam.

> **Try It Yourself (10 mins):** Explain pig butchering and seed-phrase phishing to an older relative or a friend new to crypto, in under two minutes each. Teaching is the fastest way to make your own defenses automatic.

---

### 36. Central Bank Digital Currencies Around the World

#### Why It Matters
CBDCs could change how ordinary payments work and who sees them. They're also deeply political. Engineers increasingly get asked about them, and the facts change quickly.

#### Retail vs. Wholesale
- A **retail CBDC** is digital central bank money for the public, like digital cash.
- A **wholesale CBDC** is used only between banks and financial institutions for settlement. It's less controversial and attracts many experiments, including cross-border projects run with the Bank for International Settlements (BIS).

#### Design Questions
Every CBDC must decide on offline use, **privacy** (who sees each payment), **holding limits** (so deposits don't flee banks in a crisis), who runs the wallets, and whether money is **programmable**.

#### Where Things Stand (Late 2026)
- **China (e-CNY):** the largest pilot by far, run since 2020. From January 1, 2026, e-CNY in verified wallets became interest-bearing "digital deposit money" held as commercial bank liabilities and covered by deposit insurance, a notable shift away from the pure digital-cash model.
- **Euro area (digital euro):** the ECB completed its preparation phase and has been readying the technical groundwork. The European Parliament adopted its negotiating position in mid-2026 (with offline use, privacy safeguards, holding limits and no interest) and began final negotiations with EU governments. The ECB has said a pilot could start in 2027 and a first issuance could come around 2029 if legislation is adopted. Check the ECB's digital euro page for the latest.
- **United States:** a January 2025 executive order bars federal agencies from establishing or promoting a CBDC, and the House passed the Anti-CBDC Surveillance State Act in July 2025. US policy has instead favored regulated private stablecoins (Section 37). Check congress.gov for the current status of anti-CBDC legislation.
- **Launched retail CBDCs:** the Bahamas (Sand Dollar), Nigeria (eNaira) and Jamaica (JAM-DEX) have live retail CBDCs, though adoption has generally been modest. India's e-rupee and many other projects are in pilot. Trackers such as the Atlantic Council's CBDC tracker follow the global picture.

> **Try It Yourself (10 mins):** Pick one country from a CBDC tracker. Find its CBDC's status, whether it's retail or wholesale, and one privacy design choice. Would you use it? Write two sentences on why.

---

### 37. Regulation and Taxes in General Terms

#### Why It Matters
Whether you build a wallet, work at a bank or just hold a test token, rules apply. This section is a map, not legal or tax advice; laws differ by country and change often.

#### The Big Questions Regulators Ask
- **Is this token a security?** In the US, the **SEC (Securities and Exchange Commission)** has long applied the *Howey* test: an investment of money in a common enterprise with an expectation of profit from others' efforts. The **CFTC (Commodity Futures Trading Commission)** treats assets like bitcoin and ether as commodities and oversees their derivatives. In 2026 the two agencies began coordinating through a joint "Project Crypto" and issued shared guidance classifying types of crypto assets.
- **Is this business handling customer money?** Then money-transmission, AML and KYC rules apply (Section 34).
- **Is this a stablecoin?** Then reserve, disclosure and redemption rules increasingly apply.

#### Key Laws to Know (as of December 2026)
- **United States, GENIUS Act (signed July 2025):** the first federal framework for **payment stablecoins**. Issuers must hold reserves at least 1:1 in high-quality liquid assets such as cash and short-term Treasury bills, publish reserve composition monthly, and may not pay interest to holders. Regulators were still writing implementing rules in 2026.
- **United States, market structure:** the **CLARITY Act**, which would divide oversight of crypto markets between the SEC and CFTC, passed the House in 2025 but stalled in the Senate in September 2026. Check its current status before relying on any summary.
- **European Union, MiCA (Markets in Crypto-Assets Regulation):** a single licensing regime for crypto-asset service providers and stablecoin issuers across the EU. Stablecoin rules applied from mid-2024, the full regime from December 2024, and the transitional period for existing firms ended on July 1, 2026.

#### Taxes: The Three Rules
1. **It's usually taxable.** In many countries, including the US (where the IRS treats crypto as property), selling, swapping one token for another, or spending crypto can create a taxable gain or loss, and income such as staking rewards or payment for work is usually taxable too.
2. **Keep records.** Dates, amounts, values in your home currency, fees and wallet addresses for every acquisition and disposal. In the US, brokers now report digital asset sales on Form 1099-DA; your own records still matter.
3. **See a professional** for anything beyond the simplest situation. Testnet coins have no value and create no tax event; this guide's labs are tax-free.

> **Try It Yourself (5 mins):** Find your own country's tax authority guidance on digital assets (search "<your country> tax authority crypto guidance"). Note the date it was last updated.

---

### 38. Energy and the Environmental Debate

#### Why It Matters
Bitcoin's energy use is one of the most argued-about topics in tech. A Pro Enough engineer can state both sides fairly and knows where the numbers come from.

#### The Facts Most People Agree On
- Proof of work converts electricity into security by design: the cost is the point (Section 13). Bitcoin's total consumption is comparable to that of a mid-sized country, according to trackers such as the **Cambridge Bitcoin Electricity Consumption Index**.
- Energy use is driven by miner revenue (subsidy plus fees), not by the number of transactions. More transactions don't directly mean more energy.
- Ethereum's move to proof of stake cut its energy use by more than 99.9% (Section 20).

#### The Critics' Case
Fossil-powered mining adds emissions, obsolete hardware becomes e-waste, some regions face grid strain and noise, and proof of stake shows consensus can run on far less energy.

#### The Defenders' Case
Miners chase the cheapest power, often stranded or surplus renewables and flared gas; mining can switch off quickly to help grids balance demand; a neutral, censorship-resistant network is worth the cost to its users; and traditional finance has its own footprint, though fair comparisons are hard.

#### Reading the Numbers Carefully
Estimates of the renewable share of mining vary widely by source and method. Ask who produced a figure, how they measured it, and what they're comparing it to. "Energy per transaction" is a popular but misleading metric for proof of work, because energy doesn't scale with transactions.

> **Try It Yourself (10 mins):** Find two published estimates of Bitcoin's renewable energy share from different sources. Write down each method and explain why they differ.

---

### 39. Careers in Digital Currencies

#### Why It Matters
The field hires far beyond "crypto startups." Banks, payment companies, regulators, security firms and central banks all need people who understand this stack.

| Role | What You'd Do | Skills to Build |
| :--- | :--- | :--- |
| **Smart contract engineer** | Write and test contracts | Solidity, Foundry, testing, security patterns (Sections 31 to 33) |
| **Security researcher / auditor** | Find bugs before attackers do | Reading code, EVM internals, fuzzing, bug bounty practice |
| **Protocol / core engineer** | Work on clients like Bitcoin Core, Geth or Lighthouse | C++, Go, Rust, networking, distributed systems |
| **Backend / infrastructure engineer** | Run nodes, indexers, wallets, exchange systems | Linux, containers, databases, key management |
| **Blockchain data analyst / investigator** | Trace funds, build dashboards, support compliance | SQL, Python, chain analysis heuristics (Section 16) |
| **Payments and fintech engineer** | Stablecoin and tokenized deposit integrations at banks and payment firms | Payments rails (Section 2), APIs, reliability |

**How to get noticed:** publish small, well-tested projects (your escrow with a README is a start), write clear explanations of what you learn, contribute to open-source clients or tooling (good-first-issue labels exist), and try audit contests or capture-the-flag challenges like **Ethernaut** and **Damn Vulnerable DeFi**. Be wary of jobs that pay mostly in a company's own token, and research any employer's regulatory standing.

> **Try It Yourself (15 mins):** Push your `escrow-lab` project to GitHub with a README that explains the design, the threat model (who can do what) and how to run the tests. That's a portfolio piece.

---

### 40. The "Something Broke, Now What?" Playbook

When a transaction or contract misbehaves, don't panic, and never paste a seed phrase into anything. Work the problem:

1. **Read the exact error.** Wallet and `cast` errors are specific: "nonce too low," "insufficient funds," "execution reverted: WrongState."
2. **Check the network.** Is your wallet, RPC URL and explorer all on the same chain (Sepolia vs. mainnet vs. a layer 2)?
3. **Look it up on an explorer.** Pending, failed, or succeeded? Which block? What did the logs say?
4. **Reproduce locally.** Anvil, regtest or `forge test -vvvv` give you full traces for free.
5. **Ask for help safely.** Share transaction hashes and error messages, never keys or seed phrases.

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Stuck Bitcoin transaction** | Fee rate too low for current demand | `bumpfee` (RBF) from the sending wallet, or CPFP by spending an output with a high fee (Sections 14, 29) |
| **Stuck Ethereum transaction** | Max fee below the current base fee, or an earlier nonce still pending | Send a replacement with the **same nonce** and higher fees (most wallets offer "speed up" or "cancel"); `cast send --nonce N` works too |
| **"Nonce too low" / "nonce too high"** | Your tool's nonce is out of sync with the chain | Check `cast nonce <address>`; reset the wallet's activity data; wait for or replace pending transactions |
| **Coins "missing" after sending** | Wrong network, wrong address type, or still unconfirmed | Check the transaction hash on the explorer for each candidate network; the same `0x` address may exist on several chains |
| **"Insufficient funds for gas * price + value"** | Not enough native coin for value plus maximum fee; or your account has tokens but no ETH for gas | Get more test ETH from a faucet; lower the value; remember tokens can't pay gas |
| **Contract call reverts** | A `require` or custom error fired: wrong caller, wrong state, wrong amount | Read the decoded error (`cast` and Etherscan show it); simulate with `cast call` first; reproduce in a Foundry test with `-vvvv` |
| **Deploy "succeeded" but nothing is there** | You ran `forge script` without `--broadcast` (simulation only), or checked the wrong network | Add `--broadcast`; check the RPC URL's chain with `cast chain-id` |
| **Node won't start or sync** | Wrong data directory, another `bitcoind` already running, disk full, or no peers | Read `debug.log` in the data directory; `bitcoin-cli stop` the old one; check `df -h`; `getpeerinfo` |
| **Lost seed phrase** | No backup | See below |

#### The Lost Seed Phrase Reality Check
If you've lost your seed phrase and the device holding the keys is gone or wiped, **the funds are almost certainly gone forever.** Nobody can reset it: not the wallet maker, not the blockchain, not a "recovery expert." If the device still works, back it up *right now* by writing down a new phrase or moving funds to a new, properly backed-up wallet. If you remember most of the words, legitimate open-source tools can search for a few missing words on your own offline computer, but anyone online offering to "recover" a wallet for you is overwhelmingly likely to be a scammer. For your testnet wallet, shrug, make a new one, and enjoy the lesson.

> [!CAUTION]
> **The golden rule:** never run code, sign a message or enter a phrase because a stranger, a search result or a chatbot told you to and you can't explain what it does. Crypto has no undo button.

---

## Appendix A: The "Pro Enough" Digital Currencies Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Hashes, Keys and Signatures
| Task | Command | Notes |
| :--- | :--- | :--- |
| Hash text | `printf 'hi' \| shasum -a 256` | `sha256sum` on Linux (Section 5) |
| New secp256k1 key | `openssl ecparam -name secp256k1 -genkey -noout -out k.pem` | Keep private keys private (Section 6) |
| Public key | `openssl ec -in k.pem -pubout -out k.pub` | Safe to share |
| Sign / verify | `openssl dgst -sha256 -sign k.pem -out s.sig f` / `-verify k.pub -signature s.sig f` | "Verified OK" (Section 6) |

### Bitcoin Core (regtest and signet)
| Task | Command | Notes |
| :--- | :--- | :--- |
| Start a node | `bitcoind -datadir=DIR -regtest -daemonwait` | `-signet -prune=1000` for signet (Sections 29, 30) |
| Chain status | `bitcoin-cli getblockchaininfo` | Add the same `-datadir` / network flags |
| Make a wallet | `bitcoin-cli createwallet NAME` | Then `-rpcwallet=NAME` |
| New address | `bitcoin-cli -rpcwallet=NAME getnewaddress` | `bcrt1` regtest, `tb1` signet |
| Mine blocks (regtest) | `bitcoin-cli generatetoaddress 101 ADDR` | 100-block coinbase maturity |
| Send with a fee rate | `bitcoin-cli -rpcwallet=NAME -named sendtoaddress address=A amount=1 fee_rate=5` | Fee rate in sat/vB |
| Bump a stuck tx | `bitcoin-cli -rpcwallet=NAME bumpfee TXID` | Replace-By-Fee (Section 14) |
| Inspect | `getrawmempool`, `getrawtransaction TXID 1`, `listunspent`, `getbalances` | `txindex=1` for any tx |
| Stop | `bitcoin-cli stop` | |

### Foundry
| Task | Command | Notes |
| :--- | :--- | :--- |
| New project | `forge init NAME` | (Section 31) |
| Build / test | `forge build` / `forge test -vvvv` | `--match-test`, `--gas-report`, `forge coverage` |
| Local chain | `anvil` | Prints public test keys |
| Encrypted key | `cast wallet import NAME --interactive` | Use with `--account NAME` (Section 32) |
| Deploy | `forge script PATH --rpc-url URL --account NAME --sender ADDR --broadcast` | No `--broadcast` = dry run |
| Read / write | `cast call ADDR "f()(uint256)"` / `cast send ADDR "f()" --value 0.001ether --account NAME` | Set `ETH_RPC_URL` |
| Balances, fees, nonce | `cast balance ADDR --ether`, `cast base-fee`, `cast nonce ADDR` | (Sections 19, 40) |
| Which chain? | `cast chain-id` | Sepolia is 11155111 |

### Units
| Unit | Value |
| :--- | :--- |
| 1 satoshi | 0.00000001 BTC |
| 1 gwei | 0.000000001 ETH (10^9 wei) |
| 1 wei | 10^-18 ETH |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool in this guide, in plain English.

### A
- **ACH (Automated Clearing House):** US batch system for bank-to-bank transfers.
- **Address:** An encoding of a public key hash or locking script that can receive funds.
- **Address poisoning:** A scam that plants lookalike addresses in your transaction history.
- **Alameda Research:** The trading firm tied to FTX that used customer deposits.
- **AML (Anti-Money Laundering):** Rules requiring financial firms to detect and report illicit funds.
- **AMM (Automated Market Maker):** A token pool that prices trades with a formula such as `x * y = k`.
- **Anvil:** Foundry's local Ethereum test node.
- **Approval (ERC-20):** Permission for another address to spend your tokens.
- **Arbiter:** A neutral third party who can settle an escrow dispute.
- **Arbitrum / Optimism / Base:** Popular optimistic rollups on Ethereum.
- **ASIC (Application-Specific Integrated Circuit):** A chip built for one task, such as SHA-256 mining.
- **Attestation:** An accountant's point-in-time check of an issuer's reserve claims; less than an audit.
- **Audit:** An expert review of code or financial statements.

### B
- **Base fee:** Ethereum's protocol-set, burned price per unit of gas (EIP-1559).
- **Beacon Chain:** Ethereum's proof-of-stake consensus layer.
- **Bech32 / Bech32m:** Error-detecting address encodings (`bc1q` and `bc1p`).
- **BFT (Byzantine Fault Tolerance):** Agreement that survives some dishonest participants; the Byzantine Generals Problem describes the challenge.
- **BIP (Bitcoin Improvement Proposal):** A design document for Bitcoin changes; BIP-32 defines HD wallets and BIP-39 seed phrases.
- **BIS (Bank for International Settlements):** The central banks' bank; runs CBDC experiments.
- **Bitcoin (BTC):** The first cryptocurrency, launched in 2009.
- **Bitcoin Cash:** A coin created by a 2017 hard fork over block size.
- **Bitcoin Core:** The most widely used Bitcoin node software (`bitcoind`, `bitcoin-cli`).
- **Blob:** Cheap, temporary data space on Ethereum used by rollups (EIP-4844).
- **Block / block hash / block height:** A batch of transactions; its header's hash; its position in the chain.
- **Block explorer:** A website for browsing blockchain data.
- **BOLT (Basis of Lightning Technology):** The Lightning Network specifications.
- **Bridge:** A system that moves assets between blockchains.
- **Bug bounty:** A reward for responsibly reporting vulnerabilities.
- **Bybit hack (2025):** A theft of about $1.5 billion from an exchange whose multisig signers were shown a falsified transaction.

### C
- **Cambridge Bitcoin Electricity Consumption Index:** A widely cited estimate of Bitcoin's energy use.
- **`cast`:** Foundry's command-line tool for reading and writing to chains.
- **CBDC (Central Bank Digital Currency):** Digital money issued directly by a central bank; retail or wholesale.
- **CFTC (Commodity Futures Trading Commission):** US regulator for commodities and their derivatives.
- **Chain analysis:** Tracing funds and linking addresses using public blockchain data.
- **Chainlink:** A widely used decentralized oracle network.
- **Cheatcode:** A Foundry `vm.` function that controls the test environment.
- **Checks-effects-interactions:** Update state before calling other contracts; prevents reentrancy.
- **CLARITY Act:** Proposed US law to split crypto market oversight between the SEC and CFTC.
- **Client diversity:** Running several independent implementations of a protocol.
- **Code4rena / Sherlock / Cantina:** Competitive smart contract audit platforms.
- **Coinbase transaction:** The first transaction in a block, paying the miner; spendable after 100 blocks.
- **CometBFT (formerly Tendermint):** A BFT consensus engine used in the Cosmos ecosystem.
- **Commercial bank money:** Bank deposits; a bank's liability to you.
- **Confirmation:** A block containing or built on top of your transaction.
- **Consensus:** How nodes agree on one history.
- **CPFP (Child Pays For Parent):** Speeding up a transaction by spending its output with a high fee.
- **Custodial / self-custody:** Someone else holds your keys / you do.

### D
- **DAI / USDS:** Crypto-backed dollar stablecoins from the Maker/Sky ecosystem.
- **DAO (Decentralized Autonomous Organization):** A group governed by smart contracts; The DAO was a hacked 2016 fund.
- **DeFi (Decentralized Finance):** Financial services built from smart contracts.
- **Dencun / Pectra / Fusaka:** Ethereum upgrades (2024, 2025, December 2025) that added and expanded blobs and other features.
- **Deposit insurance:** Government guarantee of bank deposits up to a limit (FDIC in the US).
- **Derivation path:** The route from a seed to a specific key, like `m/84'/0'/0'/0/0`.
- **DEX (Decentralized Exchange):** On-chain token trading without a custodian.
- **Difficulty adjustment:** Bitcoin's retargeting every 2,016 blocks to keep 10-minute blocks.
- **Digital euro:** The euro area's proposed CBDC.
- **Double spend:** Spending the same money twice.

### E
- **ECDSA (Elliptic Curve Digital Signature Algorithm):** The classic signature scheme in Bitcoin and Ethereum.
- **e-CNY:** China's central bank digital currency.
- **EIP (Ethereum Improvement Proposal):** A design document for Ethereum changes; EIP-1559 (fees), EIP-4844 (blobs), EIP-7702 (EOA code delegation).
- **EOA (Externally Owned Account):** An Ethereum account controlled by a private key.
- **Epoch / slot:** 32 slots of 12 seconds each in Ethereum proof of stake.
- **ERC-20 / ERC-721 / ERC-1155:** Ethereum token standards for fungible, non-fungible and multi-tokens.
- **Escrow:** Holding payment until conditions are met.
- **Ether (ETH):** Ethereum's native currency.
- **Ethereum Classic:** The original chain kept by those who rejected the DAO fork.
- **Ethereum:** The programmable blockchain launched in 2015.
- **Ethernaut / Damn Vulnerable DeFi:** Smart contract security practice games.
- **Etherscan:** The most widely used Ethereum block explorer.
- **EVM (Ethereum Virtual Machine):** The deterministic computer that runs Ethereum contracts.
- **Execution client / consensus client:** The two halves of an Ethereum node.

### F
- **Faucet:** A site that gives out free testnet coins.
- **FDIC (Federal Deposit Insurance Corporation):** US agency that insures bank deposits.
- **FedNow:** The US Federal Reserve's instant payment service.
- **Fee rate:** Bitcoin fee per virtual byte (sat/vB).
- **Fiat money:** Government currency not backed by a commodity.
- **Finality:** The point after which a transaction can't practically be reversed.
- **Flash loan:** An uncollateralized loan repaid within one transaction.
- **Fork:** A chain split or rule change; soft forks tighten rules, hard forks loosen or change them.
- **Form 1099-DA:** US tax form brokers use to report digital asset sales.
- **Foundry:** A Solidity development toolkit (`forge`, `cast`, `anvil`).
- **Fraud proof / validity proof:** How optimistic and ZK rollups show their results are correct.
- **FTC (Federal Trade Commission):** US consumer protection agency that takes fraud reports.
- **FTX:** A large crypto exchange that collapsed in 2022 after misusing customer funds.
- **Fungible:** Interchangeable, unit for unit.
- **Fuzz test:** A test run with many random inputs.

### G
- **Gas / gas limit:** Metered computation on Ethereum / the most a transaction may use.
- **Genesis block:** The first block of a chain.
- **GENIUS Act:** 2025 US law regulating payment stablecoins.
- **Geth / Nethermind / Besu / Erigon / Reth:** Ethereum execution clients.
- **Gwei:** One billionth of an ETH.

### H
- **Halving:** Bitcoin's subsidy cut every 210,000 blocks.
- **Hardware wallet:** A device that keeps keys offline and signs internally.
- **Hashcash:** A 1990s proof-of-work anti-spam idea that inspired Bitcoin mining.
- **Hash function / hash:** A one-way fingerprint of data (SHA-256, Keccak-256).
- **HD wallet (Hierarchical Deterministic):** A wallet deriving many keys from one seed (BIP-32).
- **Hoodi:** An Ethereum testnet aimed at validators and staking.
- **Howey test:** The US test for whether something is an investment contract (security).
- **HTLC (Hashed Timelock Contract):** A payment claimable with a secret before a deadline; Lightning's routing tool.
- **Hyperledger Fabric:** A permissioned blockchain framework for consortiums.

### I–K
- **IC3 (Internet Crime Complaint Center):** The FBI's online fraud reporting site.
- **Immunefi:** A bug bounty platform for crypto projects.
- **Impermanent loss:** An AMM liquidity provider's loss versus just holding, when prices move.
- **IPFS (InterPlanetary File System):** A content-addressed storage network often used for NFT data.
- **Keccak-256:** Ethereum's main hash function.
- **Keystore:** An encrypted file holding a private key.
- **KYC (Know Your Customer):** Identity verification required by regulated firms.

### L
- **L2BEAT:** A site rating layer 2 risks and maturity.
- **Layer 1 / Layer 2:** A base blockchain / a system built on top that inherits its security.
- **Lazarus Group:** A North Korean hacking group blamed for major crypto thefts.
- **Lighthouse / Prysm / Teku / Nimbus / Lodestar:** Ethereum consensus clients.
- **Lightning Network:** Bitcoin's payment-channel network for fast, cheap payments.
- **Liquidation:** Seizing collateral when a loan becomes undercollateralized.
- **Liquidity provider (LP):** Someone who deposits tokens into a pool.
- **Liquid staking:** Staking that gives you a tradeable token for your staked assets.
- **London upgrade:** The 2021 Ethereum upgrade that introduced EIP-1559.

### M
- **Mainnet:** The production network with real value.
- **Mempool:** A node's waiting area for unconfirmed transactions.
- **mempool.space:** A Bitcoin block explorer with mainnet, signet and testnet4 views.
- **Merge, The:** Ethereum's 2022 switch from proof of work to proof of stake.
- **Merkle tree / Merkle root:** A tree of hashes / the single hash committing to all items.
- **MetaMask / Rabby:** Popular browser wallets for Ethereum-style chains.
- **MiCA (Markets in Crypto-Assets):** The EU's crypto regulation.
- **Miner / mining pool:** A block producer in proof of work / miners combining hash power.
- **Mnemonic:** See seed phrase.
- **Monero:** A privacy-focused cryptocurrency.
- **Mt. Gox:** A Bitcoin exchange that collapsed in 2014 after massive losses.
- **Multisig:** Requiring M of N keys to spend.

### N–O
- **NFT (Non-Fungible Token):** A token with a unique ID and owner.
- **Node (full, pruned, light/SPV):** Software that verifies and relays blockchain data, with full, trimmed or minimal storage.
- **Nonce:** A miner's hash-search counter (Bitcoin) or an account's transaction counter (Ethereum).
- **Off-ramp / on-ramp:** Converting crypto to bank money / the reverse.
- **OpenSSL:** A widely used cryptography toolkit.
- **Optimistic rollup:** A rollup assumed valid unless a fraud proof challenges it.
- **Oracle:** A source of outside data for smart contracts.

### P
- **P2PKH / P2SH / P2WPKH / P2TR:** Bitcoin output types: legacy, script hash, native SegWit, Taproot.
- **Passphrase (25th word):** An optional extra secret that changes the wallets a seed derives.
- **Phishing:** Tricking someone into revealing secrets or signing something harmful.
- **Pig butchering:** A long-con relationship scam ending in a fake investment platform.
- **Pix / UPI / SEPA Instant / RTP:** Instant payment systems in Brazil, India, Europe and the US.
- **Priority fee:** An Ethereum tip to the block proposer.
- **Private key / public key:** Your secret signing number / its shareable counterpart.
- **Project Crypto:** A joint SEC and CFTC initiative on crypto rules.
- **Proof of History:** Solana's verifiable clock built from sequential hashes.
- **Proof of reserves:** An exchange's evidence of the assets it holds.
- **Proof of stake / proof of work:** Securing a chain with locked collateral / with spent computation.
- **Pseudonymous:** Identified by a pen name (an address), not a real name.
- **Pump-and-dump:** Hyping an asset to sell into the buying.
- **PYUSD / USDC / USDT:** Fiat-backed dollar stablecoins.

### Q
- **QuadrigaCX:** A Canadian exchange that failed in 2019 after its founder's death.

### R
- **RBF (Replace-By-Fee):** Replacing an unconfirmed Bitcoin transaction with a higher-fee version.
- **Reentrancy:** A bug where an external call re-enters a contract before its state updates.
- **Regtest:** Bitcoin Core's private local test mode.
- **Revert:** A failed EVM execution that undoes all state changes.
- **revoke.cash:** A tool for reviewing and revoking token approvals.
- **Ring signature:** A signature hiding the signer among decoys (Monero).
- **Rollup:** A layer 2 that posts its data and proofs to layer 1.
- **Ronin / Wormhole / Nomad:** Bridges hacked in 2022.
- **RPC (Remote Procedure Call) endpoint:** A URL your tools use to talk to a node.
- **Rug pull:** Developers draining a project after attracting money.

### S
- **Safe:** A widely used smart contract multisig wallet.
- **Sand Dollar / eNaira / JAM-DEX / e-rupee:** Retail CBDCs of the Bahamas, Nigeria, Jamaica and India.
- **Satoshi (sat) / Satoshi Nakamoto:** 0.00000001 BTC / Bitcoin's pseudonymous creator.
- **Schnorr signature:** A compact signature scheme added to Bitcoin by Taproot.
- **Script:** Bitcoin's limited language for spending conditions.
- **secp256k1:** The elliptic curve used by Bitcoin and Ethereum.
- **SEC (Securities and Exchange Commission):** US securities regulator.
- **Seed phrase:** 12 or 24 words that back up a whole wallet (BIP-39).
- **SegWit (Segregated Witness):** 2017 Bitcoin upgrade separating signature data.
- **Sepolia:** Ethereum's testnet for application developers.
- **Sequencer:** The operator ordering transactions on a rollup.
- **SHA-256:** The hash function used by Bitcoin.
- **Signet:** A public Bitcoin test network with signed blocks.
- **Slashing:** Destroying part of a validator's stake for provable misbehavior.
- **Slippage:** Getting a worse price because your trade moves the market.
- **Slither:** A static analysis tool for Solidity.
- **Smart contract:** A program deployed on a blockchain.
- **Solana:** A high-throughput proof-of-stake blockchain.
- **Solidity / Vyper:** Languages for EVM smart contracts.
- **SPV (Simplified Payment Verification):** Checking payments with headers and Merkle proofs.
- **Stablecoin:** A token designed to track a stable value, usually one dollar.
- **Stealth address:** A one-time address hiding the recipient.
- **Subsidy:** Newly created coins paid to a block's miner.

### T
- **Taproot:** 2021 Bitcoin upgrade adding Schnorr signatures and hidden script paths.
- **Terra / UST / LUNA:** The algorithmic stablecoin system that collapsed in 2022.
- **Testnet / testnet4:** A public practice network / Bitcoin's current general testnet.
- **Timelock:** A condition that funds can't move before a time or block.
- **Token:** A balance tracked by a smart contract rather than the protocol.
- **Tokenized deposit:** Bank deposit money represented on a blockchain-style ledger.
- **Travel Rule:** Requirement to share sender and recipient data on transfers.
- **Trilemma:** The claimed tension between decentralization, security and scalability.

### U–Z
- **Uniswap:** The AMM that popularized the constant product formula.
- **UTXO (Unspent Transaction Output):** A spendable "coin" in Bitcoin's model.
- **Validator:** A staker who proposes and attests to blocks.
- **Vbyte / weight unit:** Bitcoin's measures of transaction size for fees and block limits.
- **Watchtower:** A service that guards Lightning channels against cheating.
- **Wei:** The smallest unit of ETH (10^-18).
- **Witness:** The signature data section of a SegWit transaction.
- **Zcash:** A cryptocurrency with optional zk-SNARK shielded transactions.
- **ZK rollup:** A rollup that posts validity proofs to layer 1.
- **zk-SNARK / zk-STARK:** Zero-knowledge proofs that show a statement is true without revealing why.
- **zkSync / Starknet / Linea / Scroll:** ZK rollups on Ethereum.

---

## Appendix C: Where to Learn More

### Books
- ***Mastering Bitcoin* (Andreas Antonopoulos and David Harding, O'Reilly):** The standard technical deep-dive; free to read on GitHub.
- ***Mastering Ethereum* (Andreas Antonopoulos and Gavin Wood, O'Reilly):** The same treatment for Ethereum and the EVM.
- ***Bitcoin and Cryptocurrency Technologies* (Narayanan, Bonneau, Felten, Miller and Goldfeder, Princeton University Press):** The best university-level textbook; pairs with a free Princeton course.
- ***Serious Cryptography* (Jean-Philippe Aumasson, No Starch Press):** Clear modern cryptography for engineers.

### Official Docs
- **Bitcoin whitepaper (`bitcoin.org/bitcoin.pdf`) and Bitcoin Core docs (`bitcoincore.org`):** Primary sources.
- **`ethereum.org` developer docs:** Current testnets, upgrades and concepts.
- **Foundry Book (`getfoundry.sh`):** Every `forge` and `cast` command.
- **Solidity docs (`docs.soliditylang.org`):** Language reference and security considerations.
- **ECB digital euro pages and the Atlantic Council CBDC tracker:** CBDC status.

### Sites and Tools
- **`mempool.space`:** Bitcoin explorer with signet and testnet4 views.
- **Etherscan (`etherscan.io`, `sepolia.etherscan.io`):** Ethereum explorer.
- **L2BEAT (`l2beat.com`):** Independent risk ratings for layer 2s.
- **`revoke.cash`:** Review and revoke token approvals.
- **Learn Me a Bitcoin (`learnmeabitcoin.com`):** Beautifully clear technical Bitcoin explanations.

### YouTube and Courses
- **Cyfrin Updraft (`updraft.cyfrin.io`):** Free, in-depth Solidity and Foundry courses, including security.
- **Princeton's Bitcoin and Cryptocurrency Technologies course:** The lectures behind the textbook.

### Communities
- **Bitcoin Stack Exchange and Ethereum Stack Exchange:** High-quality Q&A.
- **Ethereum Magicians (`ethereum-magicians.org`):** Where Ethereum protocol changes are discussed.
- **Delving Bitcoin (`delvingbitcoin.org`):** Technical Bitcoin development discussion.

### Hands-On Practice
- **Ethernaut (OpenZeppelin):** Smart contract hacking puzzles on a testnet.
- **Damn Vulnerable DeFi:** Realistic DeFi security challenges.
- **Audit contest platforms (Code4rena, Sherlock, Cantina):** Read past reports to learn real bugs.

---

### One Final Rule of Being "Pro Enough"
You will misread an explorer, send test coins to the wrong network and watch a contract revert for a reason that seems obvious afterward. **That's how everyone learns.** Do it on testnets, keep your real keys boring and offline, read before you sign, and stay curious about the engineering long after the headlines move on.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
