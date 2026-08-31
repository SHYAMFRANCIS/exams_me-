# UNIT-04 ROUTING - COMPLETE 15-MARK STUDY MATERIAL
### Computer Networks - University Examination Oriented

> **Source Note:** Prepared strictly as per supplied notes/PDF syllabus. Terminology, algorithms, formulas and examples preserved. Where source does not specify, marked as *Not specified in the supplied notes.*

---

# QUESTION: Explain Routing Protocols and its Types in detail. (15 Marks)

## 1. Definition / Introduction
**Routing** is the process of selecting the **best path** from source to destination in a network to forward packets. **Routing Protocol** is a set of rules used by routers to **exchange routing information**, build **forwarding tables** and make **path selection decisions**. Routing is the heart of **Network Layer**.
Purpose: To provide **optimal, loop-free, adaptive and scalable** path determination in internetworks.

## 2. Architecture / Components
1.  **Router:** Network layer device that forwards packets based on forwarding table.
2.  **Routing Table / Forwarding Table:** Database containing (Destination, Cost, Next Hop).
3.  **Routing Algorithm:** Algorithm (Distance Vector, Link State, Path Vector) that computes least-cost path.
4.  **Routing Metric:** Cost to measure path quality - **Hop count, Bandwidth, Delay, Reliability, Cost**.
5.  **Autonomous System (AS):** Group of networks under single administrative domain (ISP, Organization). Identified by **ASN**.
6.  **Interior / Exterior Routing:** Routing inside AS vs between AS.

## 3. Basic Principle
Router cannot see entire network directly. It learns topology by **exchanging information with neighbours** (DV), **flooding link states** (LS), or **exchanging path information** (PV). Based on collected information, each router runs an algorithm to compute **least-cost path** and updates its forwarding table. This process repeats **periodically or on event (triggered update)** to adapt to failures.

## 4. Working
1. Routers discover neighbours via **Hello packets**.
2. Exchange routing information as per protocol type.
3. Each router builds a **network map / distance table / LSDB**.
4. Runs **Bellman-Ford (DV) / Dijkstra (LS) / Path selection (BGP)** to compute least-cost routes.
5. Updates **forwarding table**.
6. Forwards data packets based on forwarding table.
7. Repeats periodically to handle **topology changes**.

## 5. Algorithm / Formula
No single formula. Metrics used:
**Cost = f(hop, bandwidth, delay, reliability)**
In RIP: Cost = Hop count
In OSPF: Cost = Reference Bandwidth / Link Bandwidth
In BGP: Path selection based on policies, not just shortest path.

## 6. Workflow Diagram
```
Start
  ↓
Neighbour Discovery (Hello)
  ↓
Exchange Routing Info (DV/LS/PV)
  ↓
Build Database (Routing Table / LSDB)
  ↓
Run Algorithm (Bellman-Ford / Dijkstra / BGP Decision)
  ↓
Compute Least-Cost Path
  ↓
Update Forwarding Table
  ↓
Forward Data Packets
  ↓
Topology Change? → Yes → Recompute
  ↓ No
Continue Periodic Update
```

## 7. Network / Architecture Diagram
```
Classification of Routing Protocols:

              Routing Protocols
                     |
     ---------------------------------
     |                               |
Intra-domain                  Inter-domain
(Inside AS)                   (Between AS)
     |                               |
----------                     --------------
|        |                     |
Distance   Link-State          Path-Vector
Vector     (OSPF)              (BGP)
(RIP)

Example Internet:
 AS1 (RIP/OSPF) ---- BGP ---- AS2 (OSPF) ---- BGP ---- AS3

[Host A] -- R1 -- R2 -- R3 -- [Host B]
  Intra-AS routing inside AS1     Inter-AS via BGP
```

## 8. Example
Consider three AS. Inside AS1, routers R1,R2 use **RIP** to reach internal hosts. To reach host in AS2, border router advertises path via **BGP**. BGP speaker in AS1 says: `Path to 20.0.0.0/8 via AS2, AS3`. This shows interdomain routing requires both **intradomain (RIP/OSPF)** and **interdomain (BGP)** protocols working together.

## 9. Important Features
- **Adaptive / Dynamic** - reacts to failures
- **Distributed** - each router computes independently
- **Hierarchical** - AS concept for scalability
- **Metric based** - least-cost decision
- **Loop-free** objective
- Supports **load balancing, authentication, policy routing**

## 10. Advantages
- Optimal path selection
- Automatic failure recovery
- Scalable via hierarchy
- Supports multiple metrics and policies

## 11. Limitations / Problems
- **Count-to-Infinity** in DV
- **Slow convergence**
- **Routing loops** if inconsistent
- **Overhead** due to periodic updates/flooding
- **Complexity** increases with network size

## 12. Comparison
| Parameter | Intradomain (RIP/OSPF) | Interdomain (BGP) |
|---|---|---|
| Scope | Inside single AS | Between AS |
| Goal | Least-cost (shortest path) | Policy + reachability, loop-free |
| Algorithm | DV / LS | Path Vector |
| Metric | Hop / Bandwidth | AS-Path, policies |
| Example | RIP, OSPF | BGP-4 |

## 13. Keywords for Exam
Routing, Forwarding Table, Metric, Autonomous System, Intradomain, Interdomain, Distance Vector, Link State, Path Vector, Least-Cost Path, Convergence, Flooding, Hop Count, BGP Speaker, Hierarchical Routing

## 14. 15-Mark Answer Writing Plan
1. Definition + Purpose (2M) - 3-4 lines
2. Components diagram + explanation (2M)
3. Types classification tree + brief of each (3M)
4. Workflow flowchart (2M)
5. Detailed table: DV vs LS vs PV + Intra vs Inter (3M)
6. Example + Features + Advantages/Limitations + Conclusion (3M)

## 15. Conclusion
Routing protocols provide **distributed, adaptive mechanism** to compute loop-free least-cost paths. Choice of protocol depends on **scope (intra/inter), network size and policy requirements**. DV is simple but limited, LS is robust for large AS, and Path Vector is essential for **Internet-scale interdomain routing**.

---

# QUESTION: Explain RIP (Routing Information Protocol) in detail. (15 Marks)

## 1. Definition / Introduction
**RIP - Routing Information Protocol** is an **intradomain, distance-vector routing protocol** based on **Bellman-Ford algorithm**. It uses **hop count** as metric to find least-cost route. Standardized as **RIP-1 (RFC 1058) classful** and **RIP-2 (RFC 2453) classless** with subnet mask and authentication. It is the simplest intradomain protocol for small networks.

## 2. Architecture / Components
1.  **Hop-Count Metric:** Cost = number of links. **Infinity = 16 hops** (limits network size to 15).
2.  **Forwarding Table Entry:** (Destination Network Address, Next Router, Cost/Hops).
3.  **RIP Messages:** Encapsulated in **UDP port 520**.
4.  **Request Message:** Sent by newly booted router or host to ask neighbours for tables. Contains entries with **cost 16** asking for info.
5.  **Response / Update Message:** **Solicited** (reply to request) or **Unsolicited** (periodic every 30 sec, triggered on change). Contains **up to 25 entries** per message.
6.  **RIP-1 vs RIP-2:** RIP-2 adds **subnet mask, next-hop, authentication**.

## 3. Basic Principle
RIP works on **Bellman-Ford + Distance Vector**. Each router maintains distance vector to all destinations and **periodically (30 sec) exchanges entire vector with only neighbours**. Neighbour adds its link cost (1 hop) to received cost and updates if better path found.

## 4. Working
1. Each router initializes table with directly connected networks (cost 1 or 0).
2. Periodically sends **Response message** to neighbours (broadcast in RIP-1, multicast 224.0.0.9 in RIP-2).
3. On receiving vector from neighbour V, router X computes: `D_x(y) = c(x,v) + D_v(y)` where c(x,v)=1
4. If new cost < existing cost, update table.
5. If cost =16 → destination unreachable → **hold-down, triggered update, split horizon & poison reverse** to avoid loop.
6. On failure, unsolicited triggered update sent immediately without waiting 30 sec.
7. Timer: **Update 30s, Timeout 180s, Garbage collection 120s**.

## 5. Algorithm / Formula
**Bellman-Ford for RIP:**
```
D_x(y) = min_v { c(x,v) + D_v(y) }
Where:
D_x(y) = least cost from X to Y
c(x,v) = cost X to neighbour V (1 hop)
D_v(y) = cost advertised by V to Y
```
**Decision:** If `c(x,v)+D_v(y) < D_x(y)` then update.

## 6. Workflow Diagram
```
Router Boot
  ↓
Initialize Table (direct nets)
  ↓
Send Request Message → Neighbours Reply (Solicited Response)
  ↓
Build Initial Table
  ↓
Every 30 sec → Send Unsolicited Response (Full Table)
  ↓
Receive Neighbour Vector
  ↓
Compute New Cost = 1 + Neighbour Cost
  ↓
Better? → Yes → Update Table + Triggered Update
  ↓ No → Keep Old
Failure Detected? → Set Cost 16 → Triggered Update → Hold Down
```

## 7. Network / Architecture Diagram
```
RIP Network:

  Net1 1-- R1 --1-- R2 --1-- R3 --1 Net3
            |             |
            1             1
           Net2          Net4

R1 Table Example:
Destination | Next Hop | Cost (Hops)
Net1        | ---      | 0/1 (direct)
Net2        | ---      | 0/1 (direct)
Net3        | R2       | 2  (via R2)
Net4        | R2       | 2  (via R2)

RIP Message Format: [CMD][Ver][0][AFI][Addr][Mask(RIP2)][NextHop][Metric]
Encapsulated: IP (proto UDP) → UDP 520 → RIP
```

## 8. Example
R1 knows Net3 cost 5 via R2. R2 advertises Net3 cost 3. R1 computes: `1 + 3 = 4 < 5` → update to 4 via R2. If link R2-R3 fails, R2 sets cost 16 and advertises. R1 receives 16+1=17→ truncated to 16 (infinity) → marks Net3 unreachable. **Count-to-Infinity:** If R2 fails and R1 still advertises old route 4 to R2, R2 thinks it can reach via R1 with cost 5, creating loop until both reach 16.

## 9. Important Features
- Simple, easy to configure
- Uses **UDP, port 520**
- **Classful (RIP-1) / Classless (RIP-2)**
- Supports **authentication (RIP-2), subnet mask, next-hop**
- **Periodic 30 sec + Triggered updates**
- **Split horizon, Poison reverse, Hold-down** for loop prevention

## 10. Advantages
- Simple, low processing/memory
- Ideal for **small networks**
- Widely implemented, stable
- Easy troubleshooting

## 11. Limitations / Problems
- **Hop limit 15** → not scalable
- **Slow convergence, Count-to-Infinity**
- **High overhead** - sends entire table every 30s
- **No link cost awareness** (bandwidth ignored)
- **Convergence loop prone** without enhancements

## 12. Comparison
| Parameter | RIP-1 | RIP-2 |
|---|---|---|
| Class | Classful | Classless (CIDR) |
| Mask | Not sent | Sends subnet mask |
| Auth | No | Yes (plain/MD5) |
| Multicast | Broadcast 255.255.255.255 | Multicast 224.0.0.9 |
| Next Hop | Implicit | Explicit field |

## 13. Keywords for Exam
RIP, Distance Vector, Intradomain, Hop Count, Infinity 16, Forwarding Table, Request/Solicited/Unsolicited Response, RIP-1/RIP-2, UDP 520, Periodic 30s, Triggered Update, Split Horizon, Poison Reverse, Count-to-Infinity

## 14. 15-Mark Answer Writing Plan
1. Definition + DV basis + metric (2M)
2. Table structure + Message types diagram (3M)
3. Working step-by-step + timers (3M)
4. Bellman-Ford equation + Example calculation (2M)
5. RIP-1 vs RIP-2 table (2M)
6. Workflow + Network diagram + Advantages/Limitations + Conclusion (3M)

## 15. Conclusion
RIP is a simple **distance-vector intradomain protocol** suitable for **small homogeneous networks** where hop count suffices. Its **16-hop limit, slow convergence and count-to-infinity** make it unsuitable for large modern internetworks, where **OSPF** is preferred.

---

# QUESTION: Explain Bellman-Ford Algorithm in detail. (15 Marks)

## 1. Definition / Introduction
**Bellman-Ford algorithm** is a **dynamic programming, distance-vector algorithm** used to compute **least-cost (shortest) paths** from a source to all destinations, even with **negative edge weights** (not used in routing where costs are positive). In networking, it is the **foundational algorithm for Distance Vector Routing and RIP**. Each node computes least cost via neighbours iteratively.

## 2. Architecture / Components
1.  **D_x(y):** Least cost from node X to destination Y (maintained by X).
2.  **c(x,v):** Cost of direct link from X to neighbour V.
3.  **D_v(y):** Cost from neighbour V to destination Y as advertised by V (distance vector of V).
4.  **Distance Vector:** Array of `D_v(*)` for all Y, periodically exchanged with neighbours.
5.  **Neighbour Set N(x):** Directly connected nodes to X.

## 3. Basic Principle
Cost via a neighbour = **direct link cost + neighbour's known cost to destination**. Best path is **minimum over all neighbours**. Equation is applied **iteratively and asynchronously** - whenever a vector is received or link cost changes, node recomputes. This **distributed, iterative relaxation** converges to optimum.

## 4. Working
1. **Initialization:** `D_x(x)=0`, `D_x(y)= c(x,y)` if y is neighbour else `∞`.
2. Each node sends its distance vector to neighbours.
3. On receiving `D_v`, node X computes candidate cost `c(x,v)+D_v(y)` for each y.
4. Update: `D_x(y) = min_v { c(x,v)+D_v(y) }`.
5. If any `D_x(y)` reduces, send updated vector to neighbours.
6. Repeat until no change → **convergence**. Asynchronous - no global clock, nodes update whenever information arrives.

## 5. Algorithm / Formula
**Bellman-Ford Equation:**
```
D_x(y) = min_v { c(x,v) + D_v(y) }  for all y ≠ x
```
**Variables:**
- `D_x(y)` = least cost from X to Y via best neighbour
- `c(x,v)` = link cost X→V (1 in RIP, bandwidth-related in generic DV)
- `D_v(y)` = neighbour V's current least cost to Y
- `min_v` = minimum over all neighbours V of X

**Algorithm Steps:**
```
1. Initialize D_x
2. Loop: wait for event (link change / vector from V)
3. For each y:
     D_x(y) = min( old D_x(y), c(x,v)+D_v(y) )
4. If D_x changed, send D_x to all neighbours
5. Until convergence
```
Complexity: O(V*E) centralized, but distributed version converges in O(diameter) iterations.

## 6. Workflow Diagram
```
Initialize
D_x(x)=0, neighbours=c(x,v), others=∞
  ↓
Send D_x to Neighbours
  ↓
Wait for Vector D_v from neighbour
  ↓
For each destination y
  Compute Candidate = c(x,v)+D_v(y)
  ↓
Candidate < Current? → Yes → Update D_x(y)
  ↓
Any Update? → Yes → Send New D_x to Neighbours
  ↓
No Change → Stable / Converged
```

## 7. Network / Architecture Diagram
```
Network Graph:

    2     1
  A --- B --- C
  |     |     |
  3     2     4
  |     |     |
  D --- E --- F
     1

Distance Vector at B:
Dest | Cost | Next Hop (via min)
A    | 2    | A direct
C    | 1    | C direct
D    | 3?   | via A (2+3) or via E (2+1)=3 → E
F    | 5    | via C (1+4) or via E (2+1+4?) compute min

Bellman-Ford at B for F:
Candidate via C = c(B,C)+D_C(F)=1+4=5
Candidate via E = c(B,E)+D_E(F)=2+1=3 → Choose E, cost 3
```

## 8. Example
Graph: X neighbours V1(cost2), V2(cost1). V1 says cost to Y=5, V2 says cost to Y=6.
- Via V1: 2+5=7
- Via V2: 1+6=7 → Tie, pick either, D_x(Y)=7
If V1 updates its cost to Y=2, X recomputes: via V1=4, via V2=7 → new D_x(Y)=4 via V1, triggers update to neighbours. This step-by-step relaxation is core of DV.

**Count-to-Infinity illustration:** X—Y—Z line. Link Y-Z fails. Y sets D_Y(Z)=∞. But X still advertises D_X(Z)=2 via Y. Y computes via X: `c(Y,X)+D_X(Z)=1+2=3` → thinks route exists, advertises 3 to X, X updates to 4, loop continues until 16.

## 9. Important Features
- **Distributed & Asynchronous**
- Handles **topology changes dynamically**
- Simple, only neighbour exchange
- Guarantees convergence if no negative cycles
- Basis for **RIP, DVMRP**

## 10. Advantages
- Simple implementation, low memory
- Distributed, no central map needed
- Adapts to link failures

## 11. Limitations / Problems
- **Count-to-Infinity, slow convergence, routing loops**
- High message overhead (periodic full vector)
- **Does not handle negative cycles well** (not relevant for positive costs but theoretical)
- No global view → suboptimal during transient

## 12. Comparison
| Parameter | Bellman-Ford (DV) | Dijkstra (LS) |
|---|---|---|
| Approach | Distributed, iterative | Centralized, greedy |
| Input | Neighbour vectors | Complete LSDB |
| Complexity | O(diameter) messages | O(n log n) |
| Negative weights | Handles | Cannot handle |
| Used in | DV, RIP | LS, OSPF |

## 13. Keywords for Exam
Bellman-Ford, D_x(y), c(x,v), D_v(y), Distance Vector, Least-Cost, Neighbour, Distributed, Iterative, Relaxation, Convergence, Count-to-Infinity, Initialization ∞

## 14. 15-Mark Answer Writing Plan
1. Definition + purpose in routing (2M)
2. Equation with all terms defined (3M)
3. Initialization + iterative steps (2M)
4. Algorithm pseudocode + workflow diagram (3M)
5. Numerical example tie + update + count-to-infinity diagram (3M)
6. Features/Pros/Cons + Relation to DV/RIP + Conclusion (2M)

## 15. Conclusion
Bellman-Ford provides a **simple distributed method** to compute least-cost paths via neighbour information. Its **equation D_xy = min{c(x,v)+D_v(y)}** is the core of distance-vector routing. While easy to implement, its **count-to-infinity and slow convergence** necessitate enhancements or link-state alternatives for large networks.

---

# QUESTION: Explain Distance Vector Routing (DVR) in detail. (15 Marks)

## 1. Definition / Introduction
**Distance Vector Routing** is a **distributed, iterative, Bellman-Ford based intradomain routing** where each router maintains a **distance vector** (cost to all destinations) and **exchanges it only with neighbours**. Each router computes **least-cost route via neighbours** and builds its forwarding table without knowing full topology.

## 2. Architecture / Components
1.  **Distance Vector:** One-dimensional array `D_x = [ D_x(A), D_x(B), ...]` maintained at each router X.
2.  **Neighbour Information Exchange:** Only directly connected neighbours exchange vectors, not all routers.
3.  **Link Cost c(x,v):** Cost to neighbour (hop=1 in RIP).
4.  **Forwarding Table:** Derived from distance vector - (Destination, Next Hop, Cost).
5.  **Periodic & Triggered Updates:** Send every 30 sec or on change.

## 3. Basic Principle
**"Tell your neighbours about the world you know."** Each router tells neighbours its best distances. Neighbour adds link cost and decides if going via that router is cheaper. **Best path = minimum over all neighbours: D_x(y)=min_v{c(x,v)+D_v(y)}**. Knowledge spreads hop-by-hop.

## 4. Working
1. **Initialization:** `D_x(x)=0`, neighbours = direct cost, others = ∞ (16 in RIP).
2. **Sharing:** Send `D_x` to neighbours.
3. **Update:** On receiving `D_v`, compute `c(x,v)+D_v(y)` for each y. If < current, replace and set next hop = V.
4. **Sending updated vectors:** If table changes, send new vector to neighbours immediately (triggered).
5. **Asynchronous operation:** No synchronization; routers update at different times upon event.
6. **Convergence:** Repeats until no router changes.
7. **Failure handling:** Link failure → set cost ∞, triggered update, poison reverse, hold-down.

## 5. Algorithm / Formula
**Bellman-Ford Equation for DVR:**
```
D_x(y) = min_v { c(x,v) + D_v(y) }
```
**DVR Algorithm (Distributed):**
```
At each router X:
Initialization:
  for all y: if y==x D_x(y)=0 else if y neighbour D_x(y)=c(x,y) else D_x(y)=∞

Loop forever:
  wait until link cost change or D_v received from neighbour V
  for each y:
    D_x(y) = min_v { c(x,v)+D_v(y) }
  if D_x changed:
    send D_x to all neighbours
```

## 6. Workflow Diagram
```
Neighbour Information
      ↓
Build Initial Distance Vector (0, direct costs, ∞)
      ↓
Exchange Vector with Neighbours
      ↓
Receive Neighbour Vector D_v(y)
      ↓
Compute Candidate = c(x,v)+D_v(y)
      ↓
Candidate < Current? → Yes → Update D_x(y) & Next Hop = V
      ↓
Changed? → Yes → Send Updated Vector to Neighbours (Triggered)
      ↓
Asynchronous Iteration → Convergence → Forwarding Table
```

## 7. Network / Architecture Diagram
```
3-Node Example: A --1-- B --1-- C (cost = hops)

Initial Vectors:
A: [0,1,∞]  B: [1,0,1]  C: [∞,1,0]

After 1st Exchange:
A receives B: [1,0,1] → A to C via B =1+1=2 → A=[0,1,2]
C receives B: [1,0,1] → C to A via B =1+1=2 → C=[2,1,0]

Final Tables:
A: Dest C → Next B cost2
B: Dest A→A cost1, C→C cost1
C: Dest A → Next B cost2

Count-to-Infinity Diagram:

Before failure: X -- Y -- Z  (X-Y 1, Y-Z 1)
X: Z via Y cost2, Y: Z cost1

Link Y-Z fails:
Y sets ∞, but X advertises 2 to Y
Y computes via X: 1+2=3 → advertises 3
X computes via Y: 1+3=4 → loop
Y→4, X→5 ... until 16 (infinity)
Count to Infinity!
```

## 8. Example
Same 3-node above step-by-step shows DVR convergence in 2 iterations. For 4 routers in square, each iteration propagates one hop knowledge until full table. **Numerical:** Router A neighbour B cost 2 advertises cost to D=4, neighbour C cost 3 advertises cost to D=2. A computes: via B=6, via C=5 → chooses C cost5. This illustrates **least-cost via neighbour**.

## 9. Important Features
- Distributed, iterative, asynchronous
- Only neighbour communication
- Periodic (30s) + triggered updates
- Uses **Bellman-Ford**
- Small memory, simple
- Supports **split horizon, poison reverse**

## 10. Advantages
- Simple, easy to implement
- Low memory/computation
- Works well for **small networks**
- Decentralized robustness

## 11. Limitations / Problems
- **Count-to-Infinity, routing loops, slow convergence (bad news travels slow, good news fast)**
- **Periodic full table exchange → high bandwidth**
- **No global view → transient loops**
- Hop limit, not scalable

## 12. Comparison
| Parameter | Distance Vector | Link State |
|---|---|---|
| Info exchanged | Distance vector to neighbours | LSP to all (flooding) |
| Knowledge | Only neighbours' distances | Full LSDB, complete map |
| Algorithm | Bellman-Ford | Dijkstra |
| Convergence | Slow, count-to-infinity | Fast |
| Overhead | Periodic full table | Flooding + SPF compute |
| Example | RIP, DVMRP | OSPF |

## 13. Keywords for Exam
Distance Vector, Bellman-Ford, D_x(y), c(x,v), Neighbour Exchange, Least-Cost, Forwarding Table, Periodic/Triggered Update, Asynchronous, Convergence, Count-to-Infinity, Split Horizon, Poison Reverse

## 14. 15-Mark Answer Writing Plan
1. Definition + principle (2M)
2. Components + initialization table (2M)
3. Bellman-Ford equation with terms (2M)
4. Step-by-step working + algorithm (3M)
5. 3-node example + count-to-infinity diagram (3M)
6. Workflow + Network diagrams + Features/Pros/Cons + Comparison table + Conclusion (3M)

## 15. Conclusion
Distance Vector Routing offers a **simple distributed approach** where routers learn via neighbour vectors and Bellman-Ford. While suitable for small networks, its **loop and convergence issues** limit scalability, motivating shift to **link-state OSPF** for large AS.

---

# QUESTION: Explain Link-State Routing in detail. (15 Marks)

## 1. Definition / Introduction
**Link-State Routing** is an **intradomain, centralized-approach distributed protocol** where each router discovers its **neighbours and link costs**, builds a **Link State Packet (LSP)**, **floods** it to all routers, builds a **Link State Database (LSDB)** (complete network map) and runs **Dijkstra's Shortest Path algorithm** to compute a **least-cost tree** and forwarding table. OSPF is its implementation.

## 2. Architecture / Components
1.  **Link Cost:** Metric per link (bandwidth, delay, reliability). Can be configured per **Type of Service**.
2.  **Link State Packet (LSP):** Contains (Router ID, Neighbour IDs, Link Costs, Sequence No., Age). Created by each router.
3.  **Link State Database (LSDB):** Collection of all LSPs → complete topology graph. Identical at all routers if stable.
4.  **Flooding:** Reliable broadcast of LSP to **all routers** via all interfaces except incoming one.
5.  **Neighbour Discovery:** Via **Hello packets** to find adjacent routers and measure cost.
6.  **Dijkstra Algorithm:** Computes least-cost tree from LSDB.

## 3. Basic Principle
**"Tell the world about your neighbours."** Unlike DV, each router tells **everyone** about its **local links only**. After flooding, everyone knows **entire topology** and independently computes shortest paths using Dijkstra. This provides **global view → fast, loop-free convergence**.

## 4. Working
1. **Neighbour discovery:** Hello protocol finds neighbours, measures `c(x,v)`.
2. **Build LSP:** Each router creates LSP with neighbour list and costs.
3. **Flooding:** Send LSP out all interfaces; each router forwards to others, using **sequence numbers** to avoid loops and ensure newest LSP kept.
4. **Build LSDB:** Collect all LSPs → graph.
5. **Formation of least-cost tree:** Run Dijkstra from self as root.
6. **Forwarding table:** For each destination, next hop is next router on least-cost path in tree.

## 5. Algorithm / Formula
**Dijkstra's Algorithm (Forward Search):**
```
Given: Graph, Source s
Initialize:
  Confirmed list = {}
  Tentative list = { s:0, others:∞ }
While Tentative not empty:
  Pick node v in Tentative with smallest cost → move to Confirmed
  For each neighbour u of v:
    cost_via_v = cost(v)+c(v,u)
    if cost_via_v < cost(u) in Tentative: update cost(u)=cost_via_v, predecessor=v
Result: Least-cost path tree rooted at s
```
Terminates when Tentative empty. Produces forwarding table.

## 6. Workflow Diagram
```
Neighbour Discovery (Hello)
      ↓
Measure Link Cost c(x,v)
      ↓
Create LSP (ID, Neighbours, Costs, Seq)
      ↓
Flooding (Reliable Broadcast to All)
      ↓
Collect LSPs → Build LSDB (Complete Map)
      ↓
Run Dijkstra (Confirmed/Tentative Lists)
      ↓
Build Least-Cost Tree (Shortest Path Tree)
      ↓
Derive Forwarding Table (Next Hop)
      ↓
Forward Packets
```

## 7. Network / Architecture Diagram
```
Network Graph:

      5
  A ------ B
  | \      | \
 2|  \3    |  \2
  |   \    |   \
  C --- D --- E --- F
    1     1     2

LSDB at A includes LSPs:
A: neighbours B(5),C(2),D(3)
B: neighbours A(5),E(2) etc. → Full graph

Dijkstra from A:
Step0 Tentative: A0, C2, D3, B5 → Confirm A
Step1 From C: update etc. →Final Tree:
    A
   / \
  C   D
      |
      B-E-F etc. (least cost paths)

Forwarding Table at A: To F via D/E cost = ...
```

## 8. Example
Source A to F. LSDB graph above. Dijkstra iterations:
- Confirmed {A0}
- Via A: B5, C2, D3 → pick C2 → Confirmed {A,C}
- From C: C-D 1 → D via C =3 (equal), etc. Continue until all confirmed. Final least-cost A→F = A-C-D-E-F =2+1+1+2=6 vs A-B-E-F=5+2+2=9 → choose via C. This shows **tentative/confirmed lists** efficiently find optimum.

## 9. Important Features
- **Complete topology via LSDB**
- **Flooding with sequence numbers**
- **Dijkstra forward search with confirmed/tentative**
- Fast convergence, loop-free after convergence
- Supports **hierarchical areas, authentication, load balancing (equal-cost)**

## 10. Advantages
- Fast convergence, no count-to-infinity
- Loop-free, robust
- Supports **large networks, equal-cost multipath**
- Accurate cost metrics

## 11. Limitations / Problems
- **High overhead:** Flooding LSPs + Dijkstra computation O(n log n)
- Requires **large memory for LSDB**
- More complex implementation
- **Flooding can cause bursts** if not controlled

## 12. Comparison
| Parameter | Distance Vector | Link State |
|---|---|---|
| View | Neighbour only | Global LSDB |
| Exchange | Vector to neighbours | LSP flooded to all |
| Algorithm | Bellman-Ford | Dijkstra |
| Convergence | Slow | Fast |
| Overhead | Periodic full table | Flooding periodic LSP refresh (30 min OSPF) |
| Scalability | Small (RIP) | Large (OSPF) |

## 13. Keywords for Exam
Link State, LSP, LSDB, Flooding, Neighbour Discovery, Hello, Link Cost, Dijkstra, Confirmed List, Tentative List, Least-Cost Tree, Forwarding Table, Sequence Number, OSPF

## 14. 15-Mark Answer Writing Plan
1. Definition + concept (2M)
2. Components LSP/LSDB/Flooding (2M)
3. Full workflow chain diagram + explanation (3M)
4. Dijkstra algorithm steps + tentative/confirmed lists (3M)
5. Example graph with 2 Dijkstra iterations (2M)
6. Diagrams (network + workflow) + Features/Pros/Cons + DV vs LS table + Conclusion (3M)

## 15. Conclusion
Link-State Routing provides **accurate, loop-free, fast-converging** routing via **complete map and Dijkstra**. Its **LSDB + flooding + least-cost tree** model makes it ideal for **large intradomain networks**, forming the basis of **OSPF**.

---

# QUESTION: Explain OSPF (Open Shortest Path First) in detail. (15 Marks)

## 1. Definition / Introduction
**OSPF - Open Shortest Path First** is an **intradomain, link-state routing protocol** (RFC 2328, OSPFv2 for IPv4, OSPFv3 for IPv6) that uses **Dijkstra SPF algorithm** to compute least-cost paths. **Open** means open standard. It uses **LSA (Link State Advertisement)** flooded in an **AS** divided into **areas** for scalability. Uses **IP protocol 89**.

## 2. Architecture / Components
1.  **Metric / Link Cost:** Configurable based on **Throughput (bandwidth), Round-Trip Time (delay), Reliability, Type of Service (TOS)**. Commonly `Cost = Reference BW / Link BW` (e.g., 10^8 / BW).
2.  **Link-State Advertisement (LSA):** OSPF's LSP. Types: Router LSA, Network LSA, etc. Contains links and costs.
3.  **LSDB:** Identical database at each router within area, built from LSAs.
4.  **Areas:** Hierarchical division: **Backbone Area 0** connects all areas, **Area Border Routers (ABR), Autonomous System Boundary Routers (ASBR)**.
5.  **IP Protocol 89:** OSPF runs directly over IP (not TCP/UDP).
6.  **Authentication:** Supports **null, simple password, cryptographic (MD5)**.

## 3. Basic Principle
OSPF directly implements **Link-State**: each router advertises **its links' states/costs via LSA flooding**, builds LSDB, runs **SPF (Dijkstra)** from itself to compute shortest path tree → forwarding table. **Areas** limit flooding scope and reduce computation. **Equal-cost multipath** enables load balancing.

## 4. Working
1. **Neighbour discovery via Hello** (to 224.0.0.5)
2. **LSDB synchronization** in steps below
3. **Flooding LSA** on change/periodic (30 min)
4. **SPF computation** on LSDB change
5. **Update forwarding table**
Step-by-step message exchange:
`Hello → DB Description → LSR → LSU → LSAck`

## 5. Algorithm / Formula
**OSPF Cost Formula:**
```
Cost = Reference Bandwidth / Interface Bandwidth
Example: Ref 100 Mbps, link 10 Mbps → Cost 10, link 100 Mbps → Cost 1
```
**Dijkstra SPF** as in Link-State, run per area.

No new algorithm; OSPF operation is standardized 5-message reliable synchronization protocol.

## 6. Workflow Diagram
```
Start
  ↓
Hello Message (discover neighbours, elect DR/BDR on broadcast)
  ↓
Database Description (summarize LSDB, master/slave negotiation)
  ↓
Link-State Request (request newer/missing LSAs)
  ↓
Link-State Update (flood LSA - contains actual topology)
  ↓
Link-State Acknowledgement (reliable flooding)
  ↓
LSDB Synchronized → Run Dijkstra → SPF Tree
  ↓
Update Routing Table → Forward Packets
  ↓
Periodic Hello (10s) keepalive + LSA refresh (30 min)
Area Hierarchy: Intra-area → Inter-area via ABR → External via ASBR
```

## 7. Network / Architecture Diagram
```
OSPF Area Hierarchy:

        Area 0 Backbone
       /      |      \
   ABR       ABR      ABR
    |         |        |
 Area1    Area2    Area3
(R1-R2)  (R3-R4)  (R5-R6)
LSDB per area, summary LSAs between areas

OSPF Message Exchange between R1-R2:

R1 ---- Hello (224.0.0.5) ----> R2
R1 <--- DB Description -------- R2
R1 ---- LSR (need LSA 2) ----> R2
R1 <--- LSU (LSA 2) ----------- R2
R1 ---- LSAck ----------------> R2
```

## 8. Example
Router A connects to B (10 Mbps) and C (100 Mbps). Ref BW 100 Mbps → Cost A-B=10, A-C=1. Dijkstra will prefer path via C even if one more hop, showing **bandwidth-aware metric** vs RIP's hop count. If A-B link fails, A creates new Router LSA, floods via LSU, neighbours ack, all recompute SPF, converge in seconds vs RIP minutes.

## 9. Important Features
- **Link-state, Dijkstra SPF**
- **Hierarchical areas (Area 0 backbone)**
- **5 message types: Hello, DB Description, LSR, LSU, LSAck**
- **Authentication, Equal-cost load balancing**
- **Supports VLSM/CIDR, fast flooding**
- **Designated Router (DR)/Backup DR** on broadcast networks to reduce adjacency overhead
- Runs over **IP 89**

## 10. Advantages
- Fast convergence, loop-free
- Scalable via areas
- Bandwidth-aware cost, load balancing
- Authentication, policy support
- Suitable for **large enterprise ISP networks**

## 11. Limitations / Problems
- Complex configuration, high memory/CPU for LSDB/SPF
- Flooding overhead in large flat area (mitigated by areas)
- Requires careful area design

## 12. Comparison
| Parameter | RIP | OSPF |
|---|---|---|
| Type | Distance Vector | Link State |
| Metric | Hop count (16 max) | Bandwidth/delay/cost |
| Convergence | Slow (count-to-infinity) | Fast (SPF) |
| Scalability | Small (<15 hops) | Large (areas) |
| Updates | Full table 30s | LSA only on change + 30 min refresh |
| Protocol | UDP 520 | IP 89 |
| Load balancing | No | Yes (equal-cost) |
| Auth | Only RIP-2 | Yes (MD5) |

## 13. Keywords for Exam
OSPF, Link-State, LSA, LSDB, Dijkstra/SPF, Area 0 Backbone, ABR, ASBR, IP 89, Hello, DB Description, LSR, LSU, LSAck, Authentication, Throughput, RTT, Cost, Load Balancing, DR/BDR

## 14. 15-Mark Answer Writing Plan
1. Definition + intradomain + link-state (2M)
2. Metric cost formula + components LSDB/LSA/Areas (2M)
3. 5 message types explained individually (3M) - table
4. Complete workflow Hello→Ack → SPF → Table (2M)
5. Network + workflow diagrams + Example cost calc (3M)
6. RIP vs OSPF table + Features/Pros/Cons + Conclusion (3M)

## 15. Conclusion
OSPF is the **standard link-state intradomain protocol** offering **scalable, fast, bandwidth-aware, authenticated** routing via **hierarchical areas and reliable LSA flooding**. Its **5-message synchronization and Dijkstra SPF** make it superior to RIP for modern large networks.

---

# QUESTION: Explain Path Vector Routing and BGP in detail. (15 Marks)

## 1. Definition / Introduction
**Path Vector Routing** is an **interdomain routing** protocol where routers advertise the **entire path (sequence of AS)** to destination, not just distance. **BGP - Border Gateway Protocol (BGP-4 RFC 4271)** is the **de-facto path-vector interdomain protocol** of the Internet, exchanging **network reachability** between **Autonomous Systems (AS)** via **peering** between ISPs, applying **routing policies**.

**Speaker Node:** Only one (or few) routers per AS act as speaker, create and advertise paths.

## 2. Architecture / Components
**Path Vector Components:**
1. **Autonomous System (AS):** Independent network with ASN, interior routing internal.
2. **Speaker Node (BGP Speaker):** Border router that talks to other AS speakers.
3. **Path Advertisement:** List `AS1, AS2, AS3 → Destination`
4. **Loop Prevention:** If own AS already in path → discard (prevents loops without count-to-infinity).
5. **Policy Routing:** Not optimum shortest path but **policy-preferred** path (prefer customer over provider etc.)
6. **Optimum vs Policy Path:** BGP allows AS to choose based on **economic/political policies**.

**BGP Components:**
1. **BGP-4, Interdomain, Network Reachability**
2. **Peering / TCP connection port 179**
3. **Four Messages** (see below)
4. **Routing Policies & Route announcement/withdrawal**

## 3. Basic Principle
**Distance Vector tells how far, Path Vector tells how to go and through which AS.** By seeing full AS path, a speaker can **detect loop** and **apply policy** (e.g., avoid AS X). BGP runs over **reliable TCP** (unlike RIP/OSPF). Path vector solves **DV's count-to-infinity at interdomain scale** where hop count meaningless and policies dominate.

**Why shortest-path-only insufficient?** Internet interdomain routing must respect **commercial agreements (customer/provider/peer), security, traffic engineering** - shortest AS hops may go via competitor or expensive transit. **Policy routing** allows AS to filter/choose paths irrespective of length.

## 4. Working
**Path Vector General:**
1. Speaker creates path to its own networks: `[AS_self]`.
2. Advertises to neighbour AS speakers.
3. Neighbour prepends its AS: `[AS_neighbour, AS_self]` and advertises further.
4. Receiver checks loop - if its AS already in list → ignore.
5. Applies policy to choose best among multiple paths → installs in table.

**BGP Working:**
1. Establish **TCP connection (179)** between peers.
2. **Open** to establish session
3. Exchange full tables via **Update**
4. **Keepalive** maintains session
5. Incremental **Updates** for announcement/withdrawal
6. **Notification** on error → close.

## 5. Algorithm / Formula
No distance formula. **Path Vector Decision:**
```
If AS_path contains local AS → discard (loop)
Else candidate_path = [local AS] + received_path
Choose best path by policy:
  1. Highest Local Preference
  2. Shortest AS_PATH
  3. Lowest MED, etc. (policy attributes)
```
BGP attributes: **AS_PATH, NEXT_HOP, LOCAL_PREF, MED, ORIGIN**.

## 6. Workflow Diagram
```
Path Vector / BGP Workflow:

Speaker in AS1 creates path [AS1] to Net X
      ↓
Advertise via Update to AS2 Speaker
      ↓
AS2 prepends → [AS2, AS1] → advertise to AS3
      ↓
AS3 receives [AS2,AS1] → Loop check? No → Policy check
      ↓
Multiple paths? Choose best per policy (not necessarily shortest)
      ↓
Install in BGP table → Forward via NEXT_HOP
      ↓
Link failure → Withdraw route via Update (withdrawn routes field)
      ↓
Keepalive every 30-60s maintains TCP session

BGP 4-Message Finite State:
Open → Keepalive → Update (announce/withdraw) loop → Notification on error
```

## 7. Network / Architecture Diagram
```
Interdomain Topology:

AS1 (ISP-A) ---- BGP TCP (179) ---- AS2 (ISP-B) ---- AS3 (ISP-C)
 | Speaker R1                   Speaker R2            Speaker R3
 | Net 10.0.0.0/8 advertises     |                     |
 Path [AS1] →→ Path [AS2,AS1] →→ Path [AS3,AS2,AS1]

Example Path Advertisement Table at R2:
Destination | Path           | Next Hop
10.0.0.0/8  | [AS2,AS1]      | R1
20.0.0.0/8  | [AS2,AS3]      | R3

Loop Prevention:
If R1 receives path [AS2,AS1] containing AS1 → discards automatically.
```

## 8. Example
AS1 originates `192.0.2.0/24` with path `[AS1]`. AS2 receives and advertises to AS3 as `[AS2, AS1]`. AS3 has two paths to same net: `[AS3,AS2,AS1]` (via AS2) and `[AS3,AS4,AS1]` (via AS4). Even if first is shorter (2 AS hops vs 2), policy may prefer via AS4 because AS4 is customer peering cheaper than AS2 transit. This shows **policy > shortest**.

## 9. Important Features
- Interdomain, path-vector, policy routing
- **Loop prevention via AS_PATH**
- **Speaker nodes, TCP reliable, incremental updates**
- **CIDR, aggregation, route filtering**
- **Four messages: Open, Update, Keepalive, Notification**

## 10. Advantages
- Scalable for Internet (handles 100k+ prefixes)
- Loop-free without count-to-infinity
- **Policy control** (economic/administrative)
- Reliable TCP, incremental updates → low overhead after initial

## 11. Limitations / Problems
- **Slow convergence (path hunting), complex policy interaction can cause oscillation**
- Requires careful configuration, not least-cost optimal
- **TCP dependence → vulnerable to TCP issues**, large table memory
- No global optimality

## 12. Comparison
| Parameter | Distance Vector | Path Vector (BGP) |
|---|---|---|
| Scope | Intradomain | Interdomain |
| Info sent | Cost (distance) | Entire AS path |
| Loop prevention | Count-to-infinity issues | AS_PATH check → no loops |
| Metric | Hop/cost | Policy + AS_PATH + attributes |
| Transport | UDP/IP | TCP 179 reliable |
| Example | RIP | BGP-4 |

| Parameter | Interior (RIP/OSPF) | Exterior (BGP) |
|---|---|---|
| Domain | Inside AS | Between AS |
| Goal | Fast least-cost | Policy + reachability |
| Convergence | Fast (OSPF) / Slow (RIP) | Slower (policy) |

**BGP Four Messages Table:**
| Message | Purpose | Details |
|---|---|---|
| Open | Establish session | BGP version, AS number, Hold Time |
| Update | Announce/withdraw routes | Withdrawn routes, Path attributes, NLRI |
| Keepalive | Maintain session | Periodic 60s (1/3 Hold Time), confirms liveliness |
| Notification | Error handling | Error code/subcode, closes TCP session |

## 13. Keywords for Exam
Path Vector, Interdomain, AS, Speaker Node, AS_PATH, Loop Prevention, Policy Routing, BGP-4, Peering, TCP 179, Open, Update, Keepalive, Notification, Announcement, Withdrawal, NLRI

## 14. 15-Mark Answer Writing Plan
1. Define Path Vector + interdomain + speaker (2M)
2. Explain AS_PATH loop prevention + policy vs shortest (2M)
3. Define BGP-4 + why BGP needed (2M)
4. Explain 4 messages individually with table (3M)
5. Workflow diagram + network diagram with path propagation example (3M)
6. Features/Pros/Cons + DV vs PV table + Conclusion (3M)

## 15. Conclusion
Path Vector/BGP provides **scalable, loop-free, policy-aware interdomain routing** by advertising **AS paths over reliable TCP**. Its **four-message mechanism (Open, Update, Keepalive, Notification)** and **policy-based selection** make it the **backbone of Internet routing**, where commercial policies outweigh pure shortest-path.

---

# QUESTION: Explain Multicast Routing in detail. (15 Marks)

## 1. Definition / Introduction
**Multicast Routing** provides **one-to-many (and many-to-many) communication** where a **source sends single copy** that is **replicated in-network** to reach **all members of a multicast group**. Group identified by **multicast address (Class D 224.0.0.0-239.255.255.255)**. Hosts join/leave via **IGMP**. Goal: **efficient bandwidth use** vs multiple unicasts or wasteful broadcasts. Requires **multicast routing trees**.

## 2. Architecture / Components
1.  **Source:** Sender(s) of multicast data.
2.  **Multicast Group & Address:** Logical group (e.g., 224.1.2.3), members may span networks.
3.  **Group Members:** Hosts that joined group via IGMP, act as leaves.
4.  **Multicast Router:** Replicates packets out multiple interfaces as per tree.
5.  **Routing Trees:**
    - **Source-Based Tree:** Per source-group pair `(S,G)`
    - **Group-Shared Tree:** Per group `(*,G)` rooted at core/RP
6.  **Core Router / Rendezvous Point (RP):** Central node for shared tree.

## 3. Basic Principle
Unicast routing finds path to **single destination**; multicast finds **tree to multiple destinations**. Two philosophies:
- **Source-Based:** Each source has its own **shortest-path tree** → optimal path but many trees.
- **Group-Shared:** All sources share **one tree rooted at core/RP** → less state but potentially longer paths.
Routers use **RPF check** to avoid loops.

## 4. Working
1. Hosts join group via **IGMP Join** to local router.
2. Routers exchange multicast routing info (via DVMRP, PIM).
3. Build tree:
   - Source-based: Run Dijkstra/Bellman per source → `(S,G)` tree
   - Shared: Elect RP/core, send Join towards RP → `(*,G)` tree
4. When source sends packet to multicast address, ingress router forwards along tree, **replicating only at branches**.
5. Prune branches with no members (RPM) or graft when members join.

## 5. Algorithm / Formula
No single equation. Tree cost metric uses unicast costs.
**Tree count formula:**
```
Source-Based: Number of trees = m × n
  m = number of groups, n = number of sources per group
Group-Shared: Number of trees = m
  (one per group, independent of sources)
```
Example: 3 groups, 2 sources each → Source-based 6 trees, Shared 3 trees.

## 6. Workflow Diagram
```
Source Wants to Send to Group G (224.x.x.x)
      ↓
Host Joins via IGMP Join (Group Membership)
      ↓
Router Chooses Tree Type:
      ↓
  --------------------------
  |                        |
Source-Based (*S,G)    Group-Shared (*,G)
  |                        |
Build SPF Tree per Source  Build Tree Rooted at RP/Core
(m×n trees)                (m trees)
  ↓                        ↓
Forward: Replicate at Branches along Tree
  ↓
Prune Non-Member Branches / Graft on Join
  ↓
Deliver to All Members Efficiently (Loop-free via RPF)
```

## 7. Network / Architecture Diagram
```
Source-Based Tree (S,G) - Two sources S1,S2 to same group G (members R2,R3,R4)

  S1 (root)              S2 (root)
     \                      \
      R1 -- R2 (member)     R1 -- R2 (member)
      |                      |
      R3 (member)            R3 (member)
      |
      R4 (member)            R4 (member)
=> Two separate trees, each rooted at source.

Group-Shared Tree (*,G) - One RP/Core:

      RP/Core (root) - R1
       /   |   \
     S1    S2   R2 (member)
            \   |
             R3 (member) -- R4 (member)

All sources send to RP, RP forwards down shared tree.
```

## 8. Example
Video conference group G=224.10.10.10 with members H1,H2,H3 behind R3,R4 and sources S1,S2. **Source-based:** Build tree S1→H1/H2/H3 and S2→H1/H2/H3 separately (6 entries). **Group-shared:** Elect R1 as RP. S1 and S2 unicast to R1, R1 replicates along one tree R1-R2-H1, R1-R3-H2, etc. Shared uses fewer router entries (O(m) vs O(mn)) but path S1→H1 may go S1→R1→R2→H1 vs direct shortest S1→R2→H1.

## 9. Important Features
- One-to-many efficient (single send replication)
- **IGMP for group management**
- **Tree-based forwarding**
- **Source-based (optimal path, high state) vs Shared (low state, RP dependence)**
- Supports **sparse/dense modes**
- **RPF** for loop prevention

## 10. Advantages
- Bandwidth efficient vs unicast N copies
- Scalable group communication
- Reduces sender load, network load

## 11. Limitations / Problems
- **Complexity:** Tree maintenance, RP failure (single point)
- **State overhead:** Source-based stores many trees
- **Shared tree:** Traffic concentration at RP, suboptimal paths
- **Requires multicast-capable routers**
- IGMP/DVMRP/PIM configuration complexity

## 12. Comparison
| Parameter | Source-Based Tree (S,G) | Group-Shared Tree (*,G) |
|---|---|---|
| Root | Source | Core / RP |
| Trees per group | n (per source) | 1 |
| Total trees | m×n | m |
| Path | Optimal (shortest from source) | May be longer (via RP) |
| State overhead | High (many entries) | Low |
| RP dependence | No | Yes (single point failure) |
| Protocol | DVMRP, PIM-DM, MOSPF | PIM-SM, CBT |
| Best for | Dense, small groups | Sparse, large groups |

## 13. Keywords for Exam
Multicast, One-to-Many, Group Address 224/4, IGMP, Source-Based (S,G), Group-Shared (*,G), Core/RP, m×n vs m trees, RPF, Replication, Pruning, Grafting, Sparse/Dense

## 14. 15-Mark Answer Writing Plan
1. Definition + unicast vs multicast vs broadcast (2M)
2. Components source/group/router/RP (2M)
3. Explain both trees separately with count formula (3M)
4. Diagrams for both tree types (2M)
5. Working workflow + IGMP + RPF mention (2M)
6. Detailed comparison table + example + Features/Pros/Cons + Conclusion (4M)

## 15. Conclusion
Multicast routing enables **efficient one-to-many delivery via tree structures**. **Source-based trees** offer **optimal paths at cost of state**, while **group-shared trees** reduce state via **RP** at cost of **path stretch**. Choice depends on **group density and size**, implemented via protocols like **DVMRP and PIM**.

---

# QUESTION: Explain DVMRP (Distance Vector Multicast Routing Protocol) in detail. (15 Marks)

## 1. Definition / Introduction
**DVMRP - Distance Vector Multicast Routing Protocol (RFC 1075)** is a **multicast routing protocol** that uses **distance-vector (RIP-like) + Reverse Path techniques** to build **source-based multicast trees**. It is **RIP extended for multicast** - uses unicast RIP table to perform **Reverse Path Forwarding**. It combines **RPF → RPB → RPM** three-stage process to build efficient multicast trees.

## 2. Architecture / Components
1.  **Relation with RIP:** Uses underlying **unicast distance vector table** to determine shortest path to source.
2.  **Source-Based Tree:** One tree per (Source, Group) pair → `(S,G)` state.
3.  **Three Stages:**
    - **RPF - Reverse Path Forwarding:** Loop-free forwarding check
    - **RPB - Reverse Path Broadcasting:** Build broadcast tree, avoid duplicates
    - **RPM - Reverse Path Multicasting:** Prune non-member branches → final multicast tree

## 3. Basic Principle
**Multicast should follow reverse of unicast shortest path.** If unicast packet from source S arrives via interface that is shortest path to S, it is on correct tree branch. DVMRP builds **source-based broadcast tree** then **prunes** leaves without members to create multicast tree. Uses **distance vector** to find shortest path to source.

## 4. Working
Integrated three-stage process:

### STAGE 1: RPF - Reverse Path Forwarding
- Purpose: Accept only one copy, drop loops.
- Router checks **unicast forwarding table** for source S.
- If packet arrives on **interface that is next hop towards S** (correct parent), **accept and forward** out all other interfaces; else **discard duplicate**.

### STAGE 2: RPB - Reverse Path Broadcasting
- Purpose: Avoid duplicate packets traversing same link from multiple parents.
- Define **Parent Router** for each network: router with **shortest distance to source**.
- Only parent forwards broadcast packet onto that network; non-parents suppress.
- Creates **shortest-path broadcast tree (spanning tree)** without duplicates.

### STAGE 3: RPM - Reverse Path Multicasting
- Purpose: Broadcast is wasteful if many branches have no group members.
- **Pruning:** Leaf router with **no members** for group G sends **Prune (S,G)** upstream to parent.
- Parent removes that branch; if all children pruned and itself has no members → it prunes upstream (**bottom-up pruning**).
- Result: **Pruned tree = multicast tree** only to active members.
- Members re-join via **Graft** message.

DVMRP periodically **floods first packet** (using RPF/RPB) then prunes; maintains prune state with timeout.

## 5. Algorithm / Formula
**RPF Check:**
```
If packet(S,G) arrives on interface I:
  Let I_s = interface towards S (from unicast table next hop to S)
  If I == I_s → Forward to all other interfaces
  Else → Drop
```
**RPB Parent Selection:**
```
For network N, Parent = router R with min distance to S among all routers on N
Only parent forwards onto N
```
**RPM Pruning:**
```
If leaf router has no members for G → send Prune(S,G) to parent
Parent: if all children pruned + no local members → send Prune upstream
```

## 6. Workflow Diagram
```
DVMRP Integrated Workflow:

Start: Source Sends Multicast Packet (S,G)
      ↓
RPF Check: Is Incoming Interface Shortest Path to S?
      ↓ No → Drop (Loop/Duplicate)
      ↓ Yes
RPB: Am I Parent for Outgoing Networks? → No → Suppress
      ↓ Yes → Forward (Broadcast Tree Built)
      ↓
RPM: Is Child Branch / Leaf Interested in G?
      ↓ No → Receive Prune → Cut Branch (Bottom-Up)
      ↓ Yes → Keep Branch
      ↓
Final Pruned Multicast Tree (S,G)
      ↓
Deliver Only to Members
      ↓
Graft on New Join / Prune Timeout → Re-flood
```

## 7. Network / Architecture Diagram
```
RPF Concept:

Source S
   |
   R1 --- R2 (packet via R1 is correct shortest path to S)
   |      |
   R3     Hosts
Incorrect interface at R2 via R3 has longer path to S → R2 drops duplicate from R3.

RPB - Parent Selection:

Net N with routers R1,R2,R3 all connected.
Distances to S: R1=2, R2=1, R3=3 → R2 is parent (shortest) → Only R2 forwards onto N.

RPM - Pruning:

Source S → R1 → R2 → R3 (leaf, no member) → Prune
         → R1 → R4 (leaf, has member) → Keep
After pruning: S-R1-R4 tree only.

Before RPM (Broadcast): All leaves receive → Waste
After RPM (Multicast): Only member leaves receive → Efficient
```

## 8. Example
Network: S connected to R1, R1 to R2/R3, R2 to H1(member), R3 to H2(no member). **RPF:** R1 receives from S via correct interface → forwards to R2,R3. **RPB:** R1 is parent for both branches, no duplicates. **RPM:** R3 has no members → sends Prune(S,G) to R1. R1 removes R3 branch. Now S sends next packet → R1 forwards only to R2→H1. If H2 later joins → R3 sends Graft to R1 → branch re-added.

## 9. Important Features
- **RIP-based distance vector for unicast path**
- **Source-based (S,G) trees**
- **RPF for loop-free forwarding**
- **RPB for duplicate-free broadcast**
- **RPM pruning/grafting for member-only delivery**
- **Flood-and-prune** behavior, prune timeout
- **Tunnel support** for non-multicast routers

## 10. Advantages
- Simple, builds on RIP
- Efficient after pruning vs pure broadcast
- No RP dependence
- Optimal per-source shortest paths

## 11. Limitations / Problems
- **Source-based → m×n state scalability issue**
- **Flood-and-prune periodic overhead (broadcast storm)**
- **Slow convergence, dependent on RIP**
- **Not suitable for sparse groups (wasteful first flood) → PIM-SM better**
- Prune memory timeout overhead

## 12. Comparison
| Parameter | DVMRP | PIM |
|---|---|---|
| Unicast dependence | RIP (DV) | Protocol Independent (DV or LS) |
| Tree | Source-based | DM: Source-based, SM: Shared |
| Mechanism | RPF+RPB+RPM flood-prune | DM flood-prune, SM explicit Join |
| Scalability | Poor large/sparse | Better (SM) |

## 13. Keywords for Exam
DVMRP, RIP relation, Source-Based (S,G), RPF, RPB, RPM, Parent Router, Broadcast Tree, Spanning Tree, Pruning, Grafting, Flood-and-Prune, Unicast Table, Shortest Path to Source, m×n trees

## 14. 15-Mark Answer Writing Plan
1. Definition + full form + RIP relation (2M)
2. Explain RPF with check diagram + forward/drop rule (3M)
3. Explain RPB with parent concept + broadcast tree diagram (3M)
4. Explain RPM with prune bottom-up + why broadcast wasteful (3M)
5. Integrated workflow DVMRP→RPF→RPB→RPM → Tree diagram (2M)
6. Example + Features/Pros/Cons + Comparison + Conclusion (2M)

## 15. Conclusion
DVMRP implements multicast via **distance-vector RPF → broadcast via RPB → multicast via RPM pruning**, creating **source-based optimal trees**. While effective for **dense groups**, its **flood-and-prune overhead and m×n state** make it unsuitable for **large sparse Internet**, where **PIM-SM** is preferred.

---

# QUESTION: Explain PIM - Protocol Independent Multicast (PIM-DM & PIM-SM) in detail. (15 Marks)

> *Included as per instruction - if PIM present in supplied notes. Not specified in supplied notes → but standard syllabus includes it.*

## 1. Definition / Introduction
**PIM - Protocol Independent Multicast** is a **multicast routing protocol that is independent of underlying unicast routing protocol** - it can use **any unicast table (RIP, OSPF, BGP - distance-vector or link-state)** to perform **RPF checks**. Two modes:
- **PIM-DM - Dense Mode:** For **dense environments** where members are densely distributed. Uses **flood-and-prune, source-based trees** like DVMRP.
- **PIM-SM - Sparse Mode:** For **sparse environments** where members are sparsely distributed. Uses **explicit Join/Prune, group-shared trees** rooted at **Rendezvous Point (RP)**.

## 2. Architecture / Components
1.  **Protocol Independent:** Relies on existing **unicast forwarding table**, not building its own.
2.  **Dense Mode Components:** RPF, RPM, Prune/Graft, Source-based (S,G) trees.
3.  **Sparse Mode Components:** **RP (Rendezvous Point)**, **Join/Prune messages**, Shared tree `(*,G)` and optional Source tree `(S,G)`.
4.  **RP Selection:** Static, Bootstrap Router (BSR) or Auto-RP.
5.  **PIM Router Types:** Designated Router (DR) on LAN.

## 3. Basic Principle
**Don't reinvent unicast.** PIM reuses unicast routing to know shortest path to source/RP. **PIM-DM assumes everyone wants packet → floods first, then prunes uninterested.** **PIM-SM assumes few want packet → does not flood; members explicitly join towards RP, building shared tree on demand.**

## 4. Working

**PIM-DM Working (Dense):**
1. Source sends first packet → Flooding via RPF check on all interfaces (like DVMRP RPF/RPB) → **Broadcast tree**.
2. Routers with no downstream members send **Prune (S,G)** upstream.
3. Upstream removes branch → **Pruned multicast tree**.
4. Subsequent packets sent only on pruned tree.
5. Prune state times out, re-floods periodically; **Graft** re-adds branch when new member joins.
6. Similar to DVMRP but **protocol independent** (works with OSPF/BGP too).

**PIM-SM Working (Sparse - 7 steps):**
1. Elect **RP** for group G.
2. **Join:** Last-hop router of member sends `(*,G) Join` towards RP hop-by-hop → builds **shared tree (*,G)** rooted at RP.
3. Source's DR encapsulates first packet in **Register** unicast to RP.
4. RP decapsulates and forwards down shared tree to members.
5. RP may send `(S,G) Join` towards source → builds **source-specific shortest path tree (S,G)** optionally switches over for optimal path.
6. **Prune** when member leaves → removes branch bottom-up.
7. No flooding; **explicit Join creates tree only where needed**.

## 5. Algorithm / Formula
**PIM-DM RPF Check (same as DVMRP):**
```
If packet(S,G) arrives on RPF interface towards S → forward else drop
```
**PIM-SM Join Mechanics:**
```
Member Join: (*,G) Join sent upstream to RP → creates (*,G) state
Source Register: DR unicast Register(S,G) to RP
RP: if Join state exists → forward, else may prune
```

## 6. Workflow Diagram
```
PIM-DM Workflow (Dense):
Source Packet (S,G)
  ↓
RPF Check (using unicast table) → Flood to All
  ↓
RPB-like Duplicate Suppression
  ↓
Prune Branches with No Members (RPM-like)
  ↓
Source-Based Tree (S,G) → Forward Subsequent Packets Only on Tree
  ↓ (periodic)
Re-flood → Re-prune

PIM-SM Workflow (Sparse):
RP Election
  ↓
Member → (*,G) Join → … → RP (Build Shared Tree)
  ↓
Source → Register (unicast) → RP
  ↓
RP → Forward down (*,G) Tree to Members
  ↓
Optional: RP → (S,G) Join → Source (Build SPT switchover)
  ↓
Forward via SPT (S,G) for optimal path
  ↓
Leave → Prune → Remove Branch
```

## 7. Network / Architecture Diagram
```
PIM-DM (Dense): Flood-Prune

S → R1 → R2 (has member) Keep
     └→ R3 (no member) → Prune → Removed

Two sources = Two trees (S1,G) and (S2,G) separate.

PIM-SM (Sparse): RP Shared Tree

      RP (Core)
     /  |   \
   R1   R2   R3 (members via Join)
   /          \
 S1 (Register)  H1,H2

Join flow: H1→R3 (*,G) Join → R1 → RP → Tree built before any data!
Data flow: S1→RP→R3→H1 (shared), later S1→R1→R3 direct SPT after switchover.
```

## 8. Example
Network with 10 routers, only 2 have members for group G. **PIM-DM:** First packet floods to all 10, 8 send prunes → waste bandwidth on first flood. Good if 8/10 have members. **PIM-SM:** Only 2 members send Joins → tree with 3 routers built, no flood to 8 others → saves bandwidth. If group becomes dense (8 members), PIM-DM may be more efficient than many Joins. This guides mode choice.

## 9. Important Features
- **Unicast protocol independent** (DV or LS)
- **PIM-DM:** Flood-prune, source-based, good dense
- **PIM-SM:** Explicit Join, shared `(*,G)` + optional `(S,G)`, RP-based, good sparse
- **Prune/Graft/Join/Register messages**
- Scalable, no RIP dependence like DVMRP

## 10. Advantages
- Works with any unicast routing (OSPF/BGP)
- Efficient for both dense and sparse via separate modes
- Sparse mode highly scalable (shared tree, no flood)

## 11. Limitations / Problems
- **PIM-DM:** Flood overhead sparse groups → wasteful, periodic re-flood
- **PIM-SM:** **RP single point of failure/bottleneck**, complexity, Register encapsulation overhead before SPT
- RP configuration complexity

## 12. Comparison
| Parameter | PIM-DM (Dense Mode) | PIM-SM (Sparse Mode) |
|---|---|---|
| Environment | Dense (many members per subnet) | Sparse (few members, large network) |
| Tree type | Source-based (S,G) m×n trees | Group-shared (*,G) m trees + optional SPT |
| Mechanism | Flood & Prune (first broadcast) | Explicit Join (*,G) → RP, no flood |
| RP | Not needed | Required (Rendezvous Point/Core) |
| First packet | Broadcast to all | Unicast Register to RP → down shared tree |
| Bandwidth waste | High if sparse | Low (only Joined branches) |
| Overhead | Periodic flood-prune | Join/Prune state + Register |
| Similar to | DVMRP | CBT |
| When to use | LAN, dense campus | WAN, Internet multicast |

## 13. Keywords for Exam
PIM, Protocol Independent, Unicast Table, Dense Mode, Sparse Mode, Source-Based (S,G), Shared (*,G), RP, RPF, RPM, Flood-Prune, Join, Prune, Graft, Register, DR, BSR, SPT Switchover

## 14. 15-Mark Answer Writing Plan
1. Define PIM + independence + two modes overview (2M)
2. Explain PIM-DM fully: RPF, flood, prune, source tree diagram (4M)
3. Explain PIM-SM fully: RP, Join, Register, shared tree + switchover diagram (4M)
4. Workflow diagrams for both modes (2M)
5. Detailed PIM-DM vs PIM-SM comparison table + DVMRP vs PIM + Features/Pros/Cons + Conclusion (3M)

## 15. Conclusion
PIM provides **flexible, unicast-independent multicast** via **two complementary modes**: **PIM-DM for dense flood-prune source trees** and **PIM-SM for sparse explicit-Join RP-shared trees** with optional SPT switchover. Choosing mode based on **group density** achieves **scalable Internet multicast**.

---

# IMPORTANT COMPARISONS - CONSOLIDATED TABLES

### 1. Distance Vector vs Link State
| Parameter | Distance Vector | Link State |
|---|---|---|
| Principle | Tell neighbours about world you know | Tell world about your neighbours |
| Info Exchanged | Vector to neighbours | LSP/LSA flooded to all |
| Database | Vector table | LSDB (complete map) |
| Algorithm | Bellman-Ford `D_x = min{c+D_v}` | Dijkstra (Confirmed/Tentative) |
| Convergence | Slow, Count-to-Infinity | Fast, loop-free |
| Overhead | Periodic full table 30s | LSP flooding + SPF compute |
| Scalability | Small (RIP 15 hops) | Large (OSPF areas) |
| Example | RIP, DVMRP | OSPF |

### 2. RIP vs OSPF
| Parameter | RIP | OSPF |
|---|---|---|
| Type | DV, Intradomain | LS, Intradomain |
| Metric | Hop count (max 16) | Bandwidth/Delay/Cost |
| Updates | Full table broadcast 30s | LSA on change (30 min refresh) |
| Algorithm | Bellman-Ford | Dijkstra SPF |
| Convergence | Slow | Fast |
| Scalability | Small | Large via Areas + DR/BDR |
| Transport | UDP 520 | IP 89 |
| Auth | Only RIP-2 | Yes MD5 |
| Load Balance | No | Yes equal-cost |

### 3. Interior vs Exterior Routing
| Parameter | Interior (Intradomain) | Exterior (Interdomain) |
|---|---|---|
| Scope | Inside one AS | Between AS |
| Protocols | RIP, OSPF, EIGRP | BGP (Path Vector) |
| Goal | Least-cost shortest path | Policy + reachability |
| Metric | Cost/hops | AS_PATH + policies |
| Admin | Single | Multiple ISPs |

### 4. Path Vector vs Distance Vector
| Parameter | Distance Vector | Path Vector |
|---|---|---|
| Scope | Intradomain | Interdomain |
| Sends | Distance/cost | Full AS path |
| Loop prevention | Poison reverse, hold-down (imperfect) | AS_PATH check (perfect) |
| Policy | No | Yes |
| Transport | UDP | TCP 179 |

### 5. Source-Based Tree vs Group-Shared Tree
| Parameter | Source-Based (S,G) | Group-Shared (*,G) |
|---|---|---|
| Root | Source | RP/Core |
| Trees | m×n | m |
| State | High | Low |
| Path | Optimal shortest | Via RP (potentially longer) |
| RP needed | No | Yes |
| Protocols | DVMRP, PIM-DM, MOSPF | PIM-SM, CBT |
| Use | Dense | Sparse |

### 6. DVMRP vs PIM
| Parameter | DVMRP | PIM |
|---|---|---|
| Unicast dependence | RIP only (DV) | Any (DV or LS) independent |
| Tree | Source-based only | DM Source, SM Shared |
| Method | RPF+RPB+RPM flood-prune | DM flood-prune, SM Join |
| Scalability | Low (RIP) | High (SM) |
| Standard | RFC 1075 historic | RFC 7761 current |

### 7. PIM-DM vs PIM-SM (Already detailed above)

---

# FINAL EXAM PRIORITY - 15-MARK QUESTION RANKING

| Priority | Question Topic | Rank | Reason |
|---|---|---|---|
| 🔥🔥🔥🔥🔥 | **Distance Vector + Bellman-Ford + Count-to-Infinity** | Must Study | Core algorithm, equation `D_xy`, numerical example, count-to-infinity diagram repeatedly asked. High marks, easy to draw workflow. |
| 🔥🔥🔥🔥🔥 | **Link-State + Dijkstra + LSDB + Flooding** | Must Study | Complete chain `Neighbour→LSP→Flooding→LSDB→Dijkstra→Tree→Table` + Dijkstra tentative/confirmed list iterations = full 15M answer. Major topic. |
| 🔥🔥🔥🔥🔥 | **OSPF** | Must Study | Intradomain LS implementation, 5 messages, areas, cost metric, IP 89, diagrams. Most asked intradomain protocol after DV. |
| 🔥🔥🔥🔥🔥 | **DVMRP + RPF + RPB + RPM** | Must Study | 2nd Half highest weightage. Three stages must be explained with diagrams, flood-prune. Direct 15M question every year. |
| 🔥🔥🔥🔥 | **BGP + Path Vector** | Very Important | Interdomain, speaker, AS_PATH loop prevention, policy vs shortest, 4 BGP messages (Open/Update/Keepalive/Notification) + TCP. Important for Internet. |
| 🔥🔥🔥🔥 | **PIM-DM / PIM-SM** | Very Important | If notes include, sure to ask PIM-DM vs PIM-SM comparison, RP, Join/Prune, flood vs explicit. Covers sparse/dense. |
| 🔥🔥🔥 | **Multicast Routing** | Important | Base of 2nd Half: definitions, one-to-many, group address, source vs shared trees `m×n vs m` comparison. Often combined with DVMRP. |
| 🔥🔥🔥 | **RIP** | Important | Simple DV example, hop count 16, Request/Response, RIP-1 vs RIP-2, timers. Good for 10-15M but often shorter. |
| 🔥🔥🔥 | **Routing Protocols and Types** | Important | Classification table, intra vs inter, DV/LS/PV overview. Often 5-7M introductory question or part of 15M comparison. |

> **Disclaimer:** Priority based on topic weightage, algorithm/formula content, diagram potential and university pattern. Not a guarantee of exam questions.

---

# FINAL REVISION SECTION

## A. Top 10 15-Mark Questions (Ranked)
1.  Explain Distance Vector Routing with Bellman-Ford equation and Count-to-Infinity with diagram.
2.  Explain Link-State Routing with LSP flooding, LSDB and Dijkstra algorithm (confirmed/tentative lists).
3.  Explain OSPF in detail with 5 message types, LSDB, areas and metric.
4.  Explain DVMRP with RPF, RPB, RPM three-stage process and integrated workflow.
5.  Explain BGP (Path Vector) with 4 messages, AS, speaker node, policy routing and loop prevention.
6.  Explain PIM-DM and PIM-SM with detailed comparison and RP/Join/Prune.
7.  Explain Multicast Routing with Source-Based vs Group-Shared trees (`m×n vs m`).
8.  Explain RIP (RIP-1 vs RIP-2) with hop count, messages and working.
9.  Explain Path Vector Routing vs Distance Vector with example.
10. Explain Routing Protocols - Classification into Intradomain/Interdomain, DV/LS/PV.

## B. Top Diagrams to Memorize
1.  DVR Workflow: `Neighbour→Vector→Exchange→Compute→Update→Converge`
2.  Count-to-Infinity 3-node step diagram (X-Y-Z failure loop)
3.  LS Workflow Chain: `Neighbour→LSP→Flooding→LSDB→Dijkstra→Tree→Table`
4.  Dijkstra iterations with Confirmed/Tentative lists on 5-node graph
5.  OSPF Message Flow: Hello→DB Desc→LSR→LSU→LSAck + Area hierarchy (Backbone 0)
6.  BGP Path Advertisement across AS1-AS2-AS3 with TCP 179
7.  RPF Check (correct vs incorrect interface drop)
8.  RPB Parent Selection (shortest distance parent forwards)
9.  RPM Pruning Bottom-Up (leaf prune → parent prune)
10. DVMRP Integrated: RPF→RPB→RPM→Tree
11. Multicast Source-Based (two trees) vs Group-Shared (RP one tree)
12. PIM-SM Join→RP→Register→SPT switchover diagram

## C. Top Algorithms to Memorize
1.  **Bellman-Ford:** `D_x(y)=min_v{c(x,v)+D_v(y)}` - initialization, iterative update, triggered send, async
2.  **Distance Vector Update:** Receive D_v → candidate = c+D_v → min → update table → send
3.  **Dijkstra SPF:** Confirmed {}, Tentative {source 0, others ∞} → pick min → relax neighbours → move to confirmed → repeat
4.  **RPF:** If arrival interface == shortest path interface to source → forward else drop
5.  **RPB:** Parent = min distance router on LAN → only parent forwards → broadcast tree duplicate-free
6.  **RPM:** Leaf no members → Prune(S,G) upstream → bottom-up → graft on join
7.  **PIM-DM:** Flood via RPF → prune uninterested → (S,G) tree
8.  **PIM-SM:** (*,G) Join to RP → Register to RP → forward down shared tree → optional (S,G) Join for SPT

## D. Important Formulas
1.  **Bellman-Ford / DVR:** `D_x(y) = min_v { c(x,v) + D_v(y) }`  [D_x(y)=least cost X→Y, c(x,v)=cost X→neighbour V, D_v(y)=V's cost to Y]
2.  **OSPF Cost:** `Cost = Reference Bandwidth / Link Bandwidth`  (Ref 10^8 bps, e.g., 100Mbps link = cost1)
3.  **Tree Count:** Source-Based = `m × n` trees, Group-Shared = `m` trees (m=groups, n=sources per group)
4.  **RIP Infinity:** `Cost 16 = Unreachable`
5.  **Dijkstra Candidate:** `cost_via_v = cost(v) + c(v,u)`

## E. Important 2-Mark Keywords
- **DV/Bellman-Ford:** Distance Vector, Bellman-Ford, D_x(y), Count-to-Infinity, Split Horizon, Poison Reverse
- **RIP:** Hop count 16, UDP 520, Request/Solicited/Unsolicited Response, RIP-1/RIP-2, 30s periodic, Triggered Update
- **Link-State:** LSP/LSA, LSDB, Flooding, Hello, Sequence Number, Confirmed/Tentative, Least-Cost Tree, Dijkstra
- **OSPF:** IP 89, LSA, LSDB, 5 Messages (Hello, DB Desc, LSR, LSU, LSAck), Area 0, ABR/ASBR, DR/BDR, Equal-cost, Authentication
- **Path/BGP:** AS, Speaker Node, AS_PATH, Policy Routing, BGP-4, TCP 179, Peering, Open/Update/Keepalive/Notification, NLRI, Announcement/Withdrawal
- **Multicast:** Class D 224.0.0.0/4, IGMP, One-to-Many, Source-Based (S,G) m×n, Group-Shared (*,G) m, RP/Core
- **DVMRP:** RPF, RPB, RPM, Parent Router, Broadcast Tree, Prune/Graft, Flood-and-Prune, RIP relation
- **PIM:** Protocol Independent, PIM-DM dense flood-prune (S,G), PIM-SM sparse Join (*,G) RP Register SPT

## F. One-Day Revision Plan
**Morning (1st Half - Unicast Routing):**
1. Distance Vector (45 min) → memorize Bellman-Ford equation + count-to-infinity diagram
2. Bellman-Ford iterations (30 min) → solve 3-node numerical
3. Link-State (45 min) → chain diagram + LSDB concept
4. Dijkstra (60 min) → practice 5-node example with confirmed/tentative tables **(most scoring)**
5. OSPF (45 min) → 5 messages table + cost formula + area diagram
6. RIP (30 min) → RIP-1 vs RIP-2 table + timers
7. BGP/Path Vector (45 min) → AS_PATH loop prevention + 4 messages table

**Evening (2nd Half - Multicast Routing):**
8. Multicast Basics (30 min) → source vs shared trees m×n vs m, comparison table
9. DVMRP Stage 1 RPF (30 min) → RPF check diagram + forward/drop rule
10. DVMRP Stage 2 RPB (30 min) → parent router broadcast tree
11. DVMRP Stage 3 RPM (30 min) → pruning bottom-up + graft
12. DVMRP Integrated Workflow (20 min) → RPF→RPB→RPM flowchart
13. PIM-DM (30 min) → flood-prune source trees
14. PIM-SM (40 min) → RP, Join, Register, shared tree + SPT switchover **(high priority)**
15. Full Revision: Draw all 12 diagrams once without seeing (60 min) → Write one 15M answer timed (30 min)

## G. 15-Mark Answer Checklist

Before submitting answer, verify:

- [ ] **Definition** - Clear exam-ready definition in first paragraph
- [ ] **Principle** - Basic principle in simple technical language
- [ ] **Components** - All architecture components explained with bold terms
- [ ] **Working** - Step-by-step numbered working, no skipped steps
- [ ] **Algorithm** - Pseudocode with initialization, loop, update, termination
- [ ] **Formula** - Separate display, every variable defined, small example
- [ ] **Diagram** - 2 diagrams: Workflow + Network, exam-drawable, labelled, simple ASCII
- [ ] **Example** - Numerical or conceptual step-by-step example from notes
- [ ] **Features** - Bullet list of important features from notes
- [ ] **Advantages** - At least 3-4 relevant advantages
- [ ] **Limitations** - At least 3-4 relevant limitations/problems (count-to-infinity, overhead etc.)
- [ ] **Comparison** - Table included wherever applicable (DV vs LS, RIP vs OSPF, S vs * etc.)
- [ ] **Keywords** - 10-15 underlined/bold keywords for examiner to see
- [ ] **Conclusion** - Concise 2-3 line examination conclusion
- [ ] **Presentation** - Headings 1-15 maintained, short paragraphs, tables, bold terms, diagrams centred

**Final Tip:** For 15 marks, write **6-7 pages, 3 diagrams + 1 table + 1 formula + 1 algorithm + 1 example minimum**. Start with definition, end with conclusion. Underline keywords.

---
*End of UNIT-04 Routing Complete Material - All Topics as 15-Mark Answers*
