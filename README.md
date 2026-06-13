# EigenLayer AVS Authority Scorer — Project Spec

## Background: What is this and why does it matter?

### Staking in one paragraph

Ethereum, one of the largest blockchain networks, runs on a system called Proof of Stake. Instead of computers solving energy-intensive puzzles to validate transactions (like Bitcoin), Ethereum asks participants to lock up ETH (its native currency) as a financial guarantee of honest behavior. If you lock up 32 ETH and agree to validate transactions, you earn a yield — roughly 3–5% per year — in exchange for keeping the network honest. This locked ETH is called your *stake*, and the act of locking it is called *staking*.

### What is EigenLayer?

EigenLayer is a protocol built on top of Ethereum that lets stakers put their already-staked ETH to work for additional services — without unlocking it. Think of it like a bank that lets you use your savings account balance as collateral for multiple loans simultaneously. In EigenLayer's case, the "loans" are security guarantees: your ETH backs the honesty of additional services called **Actively Validated Services (AVSs)**.

AVSs are protocols that need trustworthy, economically-backed validators to function — things like oracle networks (services that feed real-world data onto blockchains), data availability layers, cross-chain bridges, and AI inference verification systems. Instead of each AVS bootstrapping its own validator set from scratch, they rent security from EigenLayer's existing pool of staked ETH.

### The three roles

| Role         | What they do                                                    | Analogy                             |
| ------------ | --------------------------------------------------------------- | ----------------------------------- |
| **Staker**   | Locks up ETH, delegates to an operator                          | A depositor putting money in a bank |
| **Operator** | Runs the actual node software for AVSs, accepts delegated stake | A bank that invests deposits        |
| **AVS**      | The service consuming the security, defines slashing rules      | A business borrowing from the bank  |


### The core risk: slashing

If an operator violates an AVS's rules — or more dangerously, makes an operational mistake like running duplicate validator keys — the AVS can *slash* their stake. Slashing means a portion of the operator's locked ETH is permanently destroyed. Because operators accept delegated stake from stakers, a slashing event hurts both.

**Note (April 2025 update):** EigenLayer activated slashing on mainnet on April 17, 2025 and introduced **Unique Stake Allocation** (ELIP-002). This mechanism isolates slashable stake per AVS, meaning the same chunk of capital is no longer freely exposed to every AVS simultaneously. The original model — where any one of an operator's AVSs could slash the full principal — has been partially modified. The edge weight logic in `weights.py` and the risk framing in this spec should be revisited in light of this change.

The critical insight under the original model: the **same ETH** backed every AVS an operator registered with simultaneously. If you were restaked to five AVSs, any one of them could slash your full principal. You weren't splitting your ETH — you were pledging it in full to each AVS at the same time. This means risk compounded rather than diversified. Unique Stake Allocation changes this dynamic; consult the EigenLayer docs for the current enforcement model.

### The problem this project solves

With hundreds of operators and dozens of AVSs, a restaker or operator faces a genuinely hard question: **which AVSs are actually trustworthy, and which combination of AVSs gives the best risk-adjusted yield?**

Currently, nobody answers this question systematically. Participants make decisions based on:

- Raw yield (higher yield = better, ignoring risk)
- Brand recognition (big names = safe, regardless of slashing contract quality)
- Gut feel


This project builds a data-driven, on-chain scoring system that identifies high-quality AVSs using the behavioral signals of sophisticated operators — and then uses those scores to construct an optimal portfolio of AVS exposures.

---


## System overview

The system has three stages:

```
Stage 1: Data Collection
    Index on-chain EigenLayer events
    → Build a weighted bipartite graph (operators ↔ AVSs)

Stage 2: Scoring
    Run weighted HITS on the graph
    → Produce authority scores (AVS quality) and hub scores (operator quality)

Stage 3: Output
    Expose scores via API and dashboard
    → Update continuously as on-chain state changes

```

The MVP covers all three stages at a basic level. The expansion roadmap adds sophistication to each.

---


## Core concept: why graph analysis?

### The bipartite structure

EigenLayer's operator-AVS relationship is naturally a bipartite graph — a graph with two distinct node types where edges only connect nodes of different types. Operators connect to AVSs they've opted into; AVSs connect to operators who've registered with them.

```
Operator A ──────────────► AVS 1
Operator A ──────────────► AVS 2
Operator B ──────────────► AVS 1
Operator B ──────────────► AVS 3
Operator C ──────────────► AVS 2
Operator C ──────────────► AVS 3

```

This structure encodes implicit information. When a large, reputable operator opts into an AVS, they've implicitly done due diligence: read the slashing contract, assessed the team, evaluated the yield against the risk. Their presence is a signal. When they exit, their absence is also a signal.

### Why HITS fits naturally

HITS (Hyperlink-Induced Topic Search) is a graph algorithm originally designed to rank web pages by separating nodes into two roles:

- **Hubs** — nodes that link to many good authorities (operators in our case)
- **Authorities** — nodes that are linked to by many good hubs (AVSs in our case)


The scores reinforce each other mutually:

- An AVS's authority score increases when high-hub operators point to it
- An operator's hub score increases when they point to high-authority AVSs


This is exactly the semantics we want. A sophisticated operator choosing an AVS is an endorsement. A high-authority AVS is one that sophisticated operators have consistently chosen. The algorithm makes this intuition mathematically precise.

---


## MVP specification

### Goals

- Build and maintain a live weighted bipartite graph of EigenLayer operators and AVSs from on-chain data
- Run weighted HITS continuously, updating scores as on-chain state changes
- Expose scores via a simple REST API and a basic web dashboard
- Store a time series of scores for trend analysis


### Non-goals for MVP

- GNN-based predictive modeling
- Monte Carlo portfolio simulation
- Slashing probability estimation
- OpenRank integration
- Mobile interface

---


## Data layer

### Source

All data comes from Ethereum mainnet via EigenLayer's deployed smart contracts. Two indexing options:

**Option A — The Graph (recommended for MVP)**

EigenLayer has a community subgraph that exposes structured event data via GraphQL. Fastest path to clean data without running infrastructure. The Messari EigenLayer subgraph on The Graph's decentralized network is the recommended starting point (see [References](#references)).

```
query GetOperatorAVSRegistrations {
  operatorAVSRegistrationStatuses(
    where: { status: 1 }
    orderBy: blockNumber
  ) {
    operator { id }
    avs { id }
    blockNumber
    blockTimestamp
    status
  }
}
```

**Option B — Direct RPC**

Subscribe to raw contract event logs via web3.py. More control, more maintenance overhead. Better for production; overkill for MVP.

### Events to index

| Event                                                           | Meaning                          | Graph operation               |
| --------------------------------------------------------------- | -------------------------------- | ----------------------------- |
| `OperatorAVSRegistrationStatusUpdated(operator, avs, status=1)` | Operator opted into AVS          | Add edge                      |
| `OperatorAVSRegistrationStatusUpdated(operator, avs, status=0)` | Operator exited AVS              | Mark edge inactive            |
| `StakerDelegated(staker, operator)`                             | Staker delegated ETH to operator | Update operator stake weight  |
| `StakerUndelegated(staker, operator)`                           | Staker removed delegation        | Update operator stake weight  |
| `SlashingExecuted(operator, avs, amount)`                       | Slashing event occurred          | Record, use in future scoring |


### Storage

Two stores:

**Graph store** — an in-memory NetworkX DiGraph, rebuilt or updated on each relevant event. For MVP, persisted to disk as a pickle between restarts.

**Time series store** — SQLite for MVP (upgrade to TimescaleDB later). Schema:

```
CREATE TABLE hits_scores (
    id            INTEGER PRIMARY KEY,
    timestamp     INTEGER,        -- unix timestamp
    block_number  INTEGER,
    address       TEXT,           -- operator or AVS address
    node_type     TEXT,           -- 'operator' or 'avs'
    hub_score     REAL,
    auth_score    REAL
);

CREATE TABLE edges (
    id              INTEGER PRIMARY KEY,
    operator        TEXT,
    avs             TEXT,
    entry_block     INTEGER,
    exit_block      INTEGER,      -- null if still active
    stake_weight    REAL,
    active          INTEGER       -- 1 or 0
);
```

---


## Graph construction

### Node types

**Operator nodes** — one per unique operator address. Attributes:

- `total_stake`: sum of all delegated ETH in wei
- `avs_count`: number of currently active AVS registrations
- `entry_block`: block of first registration on EigenLayer


**AVS nodes** — one per unique AVS address. Attributes:

- `operator_count`: number of currently active operators
- `total_stake_backing`: sum of stake across all active operators
- `age_blocks`: blocks since first operator registered


### Edge construction

Each active operator → AVS registration is a directed edge. Each edge has a **composite weight** computed from three components:

**1. Stake weight** (normalized, 0–1)

How much ETH the operator has delegated, relative to the largest operator in the network. Larger operators have more skin in the game and their choices carry more signal.

```
stake_weight = operator_stake / max_stake_in_network
```

**2. Tenure score** (0–1)

How long the operator has been in this specific AVS. Longer tenure signals conviction rather than yield chasing.

```
tenure_blocks = current_block - entry_block
max_tenure = current_block - genesis_block
tenure_score = tenure_blocks / max_tenure
```

**3. Entry timing bonus** (0–1)

Operators who entered an AVS early — before it was widely adopted — demonstrated genuine judgment rather than momentum following. This decays as the AVS matures and entry becomes consensus.

```
avs_age_at_entry = entry_block - avs_first_operator_block
avs_current_age = current_block - avs_first_operator_block

# earlier entry = higher score
# 1.0 if first operator, decays toward 0 as AVS matures
timing_bonus = 1.0 - (avs_age_at_entry / avs_current_age)
```

**Composite edge weight**

```
STAKE_WEIGHT   = 0.5
TENURE_WEIGHT  = 0.3
TIMING_WEIGHT  = 0.2

composite = (
    STAKE_WEIGHT  * stake_weight +
    TENURE_WEIGHT * tenure_score +
    TIMING_WEIGHT * timing_bonus
)
```

The weights are tunable hyperparameters. The 0.5/0.3/0.2 split is an initial reasonable prior: stake dominates because it's the most direct signal of commitment, but tenure and timing add meaningful signal about conviction and judgment quality.

---


## Weighted HITS algorithm

### Why weighted HITS over standard HITS

Standard HITS treats all edges equally — an operator with 10 ETH staked carries the same signal as one with 100,000 ETH. The composite edge weight corrects this, making the mutual reinforcement reflect the quality and conviction of operator choices rather than just their count.

### Algorithm

```
import numpy as np

def weighted_hits(G, operators, avs_list, max_iter=200, tol=1e-8):
    """
    Weighted HITS on a bipartite operator-AVS graph.
  
    G:          NetworkX DiGraph with 'composite_weight' on each edge
    operators:  list of operator node ids
    avs_list:   list of AVS node ids
  
    Returns:    (hub_scores dict, authority_scores dict)
    """

    # initialize scores uniformly
    hub  = {n: 1.0 for n in operators}
    auth = {n: 1.0 for n in avs_list}

    for iteration in range(max_iter):

        # authority update
        # each AVS's score = weighted sum of hub scores of operators pointing to it
        auth_new = {}
        for avs in avs_list:
            auth_new[avs] = sum(
                hub[op] * G[op][avs]['composite_weight']
                for op in G.predecessors(avs)
                if G.has_edge(op, avs) and G[op][avs].get('active', True)
            )

        # hub update
        # each operator's score = weighted sum of authority scores of AVSs it points to
        hub_new = {}
        for op in operators:
            hub_new[op] = sum(
                auth[avs] * G[op][avs]['composite_weight']
                for avs in G.successors(op)
                if G.has_edge(op, avs) and G[op][avs].get('active', True)
            )

        # normalize (L2)
        auth_norm = np.sqrt(sum(v**2 for v in auth_new.values())) or 1
        hub_norm  = np.sqrt(sum(v**2 for v in hub_new.values()))  or 1

        auth_new = {k: v / auth_norm for k, v in auth_new.items()}
        hub_new  = {k: v / hub_norm  for k, v in hub_new.items()}

        # check convergence
        auth_delta = max(abs(auth_new[k] - auth[k]) for k in auth)
        hub_delta  = max(abs(hub_new[k]  - hub[k])  for k in hub)

        auth, hub = auth_new, hub_new

        if auth_delta < tol and hub_delta < tol:
            break

    return hub, auth
```

### Score seeding for continuity

Rather than initializing uniformly on each run, the system seeds scores from the previous run's output. This gives the algorithm memory — scores accumulate history rather than restarting from scratch every cycle, which smooths out noise from single large operator movements.

```
hub  = previous_hub_scores  or {n: 1.0 for n in operators}
auth = previous_auth_scores or {n: 1.0 for n in avs_list}
```

### Update cadence

For MVP: re-run HITS every 10 minutes via a scheduled job, or immediately after any relevant on-chain event is detected. HITS on a graph of a few hundred nodes converges in milliseconds, so the compute cost is negligible.

---


## Output layer

### REST API (FastAPI)

```
GET /avs
    Returns all AVSs sorted by authority score (descending)
    Query params: limit, min_score

GET /avs/{address}
    Returns full profile for a single AVS:
    authority score, operator list with hub scores,
    score history (last 30 days), edge weights

GET /operators
    Returns all operators sorted by hub score (descending)

GET /operators/{address}
    Returns full profile for a single operator:
    hub score, AVS list with authority scores,
    stake weight, score history

GET /scores/history?address={address}&days={n}
    Returns time series of hub/authority scores for any node

```

### Dashboard (minimal, React)

Three views:

**AVS leaderboard** — table of AVSs ranked by authority score. Columns: address (truncated), authority score, operator count, total stake backing, 7-day score change. Clicking a row opens the AVS detail view.

**Operator leaderboard** — same structure for operators ranked by hub score.

**Score history chart** — line chart of authority or hub score over time for a selected address. Useful for spotting score acceleration or decay as a leading indicator.

No authentication required for MVP — read-only public data.

---


## Project structure

```
eigenlayer-hits/
├── indexer/
│   ├── client.py          # The Graph / RPC client
│   ├── events.py          # event parsing and normalization
│   └── sync.py            # polling loop, event-driven updates
├── graph/
│   ├── builder.py         # constructs NetworkX graph from indexed events
│   ├── weights.py         # composite edge weight computation
│   └── hits.py            # weighted HITS implementation
├── store/
│   ├── db.py              # SQLite interface
│   └── models.py          # score and edge schemas
├── api/
│   ├── main.py            # FastAPI app
│   └── routes.py          # endpoint definitions
├── dashboard/
│   └── src/               # React frontend
├── config.py              # RPC endpoints, contract addresses, weight params
├── scheduler.py           # periodic HITS re-run
└── requirements.txt

```

---


## Implementation plan

### Week 1 — data layer

- Set up The Graph client, query historical operator-AVS registration events
- Parse and normalize events into edge list format
- Build SQLite schema, populate with historical data back to EigenLayer genesis
- Verify edge counts against EigenLayer's own dashboard


### Week 2 — graph and scoring

- Implement graph builder from edge list
- Implement composite edge weight calculation
- Implement weighted HITS with seeded initialization and convergence check
- Run on historical snapshot, sanity check that known large operators (P2P, Figment, Blockdaemon) receive high hub scores


### Week 3 — live updates and storage

- Implement polling loop for new events
- On each new event, update graph and re-run HITS
- Store each run's scores to SQLite time series table
- Verify score stability between runs with no new events


### Week 4 — API and dashboard

- Build FastAPI endpoints
- Build React dashboard with leaderboard and score history chart
- Deploy to a simple VPS (Hetzner or DigitalOcean, ~$10/month)

---


## Known limitations of MVP

**Endorsement ≠ quality** — HITS measures operator consensus, not ground truth safety. A popular AVS is not necessarily a safe AVS; it's one that many operators chose, which is correlated with safety but not identical to it.

**No negative signals** — an operator exiting an AVS is represented as edge removal, not an active negative vote. High-hub operator exits carry strong negative information that this system doesn't fully capture.

**Popularity bias** — early AVSs (EigenDA especially) will dominate authority scores simply due to time in market, not necessarily because they are safer than newer alternatives.

**Sparse slashing data** — with only ~14 months of slashing-live data, there is insufficient empirical evidence to validate whether high authority scores actually predict lower slashing probability. The MVP makes no claim about predictive validity — it measures consensus, not outcomes.

**Static edge weights** — the 0.5/0.3/0.2 weighting of stake, tenure, and timing is a reasonable prior but is not empirically derived. These should be treated as tunable parameters and revisited as outcome data accumulates.

**Unique Stake Allocation** — the edge weight model assumes full stake exposure per AVS (the pre-April 2025 model). With Unique Stake Allocation now live, slashable stake is isolated per AVS rather than shared across all. The stake weight component in `weights.py` should be updated to reflect allocated stake per operator-AVS pair rather than total operator stake once that data is reliably queryable on-chain.

---


## Expansion roadmap

This section describes how the system grows beyond MVP. Each item is a meaningful increase in complexity and is out of scope until the MVP is validated.

### Multi-factor scoring model

Replace the single HITS authority score with a composite of independent signals, each capturing a different dimension of AVS quality:

| Factor                            | What it measures                 | Data source                          |
| --------------------------------- | -------------------------------- | ------------------------------------ |
| HITS authority score              | Operator consensus / endorsement | On-chain opt-in graph                |
| Slashing contract complexity      | Technical risk                   | Static analysis of deployed contract |
| Audit quality score               | Security rigor                   | Scraped audit reports                |
| Reward sustainability ratio       | Yield quality                    | Protocol revenue vs. token emissions |
| Operator retention rate           | Smart money conviction           | Opt-out event history                |
| Dependency betweenness centrality | Systemic / contagion risk        | Infrastructure dependency graph      |


These factors can be combined via equal weighting initially, then via regression fit as slashing outcome data accumulates.

### Dependency graph and contagion analysis

Extend the graph to include a third node type: shared infrastructure (oracle feeds, bridges, L1 contracts, shared client software). Edges from AVSs to infrastructure nodes encode dependency relationships. Betweenness centrality on infrastructure nodes identifies systemic chokepoints — single points of failure that could trigger correlated slashing across multiple AVSs simultaneously. This is the risk that HITS is completely blind to.

### Monte Carlo portfolio simulation

Given per-AVS risk estimates and a correlation matrix derived from the dependency graph, simulate the joint distribution of slashing losses across candidate AVS portfolios. Output is an efficient frontier — a curve of optimal portfolios at each yield/risk tradeoff — enabling principled AVS portfolio construction rather than ad-hoc selection. This is the bridge from scoring to actionable capital allocation.

### Temporal Graph Networks (TGN)

Replace weighted HITS with a learned model. TGN is a PyTorch Geometric architecture designed for dynamic graphs where edges appear and disappear over time — exactly the structure of operator opt-in and opt-out events. The model learns operator and AVS embeddings from historical event sequences, producing authority estimates that reflect not just current graph structure but the full history of relationship formation and dissolution. Requires sufficient slashing event data for supervised training — realistically viable in 12–18 months.

### OpenRank integration

Once the methodology is validated and the system is intended for public consumption, port the scoring computation to OpenRank. This replaces the self-hosted HITS runner with a decentralized compute network that produces cryptographically verifiable scores. External operators and stakers can then trust the scores without trusting the builder, which is a prerequisite for the system to influence real capital allocation decisions at scale.

---

## References

- [EigenLayer Docs](https://docs.eigenlayer.xyz/eigenlayer/overview) — contracts, architecture, slashing mechanics, and Unique Stake Allocation (ELIP-002)
- [Messari EigenLayer Subgraph](https://thegraph.com/explorer/subgraphs/68g9WSC4QTUJmMpuSbgLNENrcYha4mPmXhWGCoupM7kB) — The Graph decentralized network, used in `indexer/client.py`
- [The Graph — Querying Subgraphs](https://thegraph.com/docs/en/subgraphs/querying/querying-the-graph/) — GraphQL query reference for The Graph API
