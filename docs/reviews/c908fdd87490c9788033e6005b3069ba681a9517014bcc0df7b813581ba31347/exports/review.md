# Architectural Storyboard

**Written declaration modified**

- Build time: Written declaration modified. Compilation was not measured.
- Runtime: Written control construct observed without a paired function. Execution is not established.
- Review: Is there a corresponding decision on the other side?

Analysis was limited. This is a selection, not a complete inventory.

# Public architecture review

Static source evidence, not runtime verification or merge approval.

Baseline: 6aa4b5147a7d8fa346cbd0964418a40433029e86
Proposal: cdada5704d9fe903398d4354b50bb13cbad6c258

# High-Level Design

Commit: 6aa4b5147a7d8fa346cbd0964418a40433029e86  
Design: design-2b572e7537761ae9d61aa2c08d751021ebf5e27b1c315e45d4977a717d8b7cf6  
Generator: csb-hld-rust-static-v3  
Scope: public-scope-822ac8eb09dbc89ae029fdc92ffdf51fa7bdd1c42da8cb01057a952a657a9f47  
State: AwaitingConfirmation

The static profile is Rust public declarations, explicit package dependencies, schema artifacts and static deployment configuration; runtime behavior unverified. User assertions remain separate from source observations. This is not runtime verification.

```mermaid
flowchart LR
  na28196afeade45caed3171895fa03c044528c247d3d48e4013bd2bb4c37cb4ef["src"]
```

## identity


## system context

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## components

### src

- source&#95;presence: Selected source or manifest observed at this exact commit (ObservedStructure; evidence evidence-de19e3888a01a079d24484f3e91bc293f4e9b9dcab8279ba07a397b0e0b0c95e)
- Unknown: 1 bounded native analysis limitations; static coverage is incomplete
- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## interactions

### OrderService

- public&#95;signature: pub struct OrderService; (ObservedStructure; evidence evidence-952e11c242ddf5f57424a11afb54263029621b88f2f35a7b05eb3ce04c8429fd)
### new

- public&#95;signature: pub fn new()-&gt;Self (ObservedStructure; evidence evidence-068482aaa3ae0ac2cf5f1bfb53835161a7b33c8b58a6d7c62987e7713a4f732c)
### place&#95;order

- public&#95;signature: pub fn place&#95;order(&amp;self,amount:u64)-&gt;bool (ObservedStructure; evidence evidence-137587143890ecda6319c53ca4047b39326547000ceb53c35ff0e31aa9f8a005)
- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## data ownership

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## deployment

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## constraints

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## major flows

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## review state

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## Source evidence

- evidence-068482aaa3ae0ac2cf5f1bfb53835161a7b33c8b58a6d7c62987e7713a4f732c: src/lib.rs:4-6, commit 6aa4b5147a7d8fa346cbd0964418a40433029e86, blob 2998d5cb360492c303447c7c78546fbba7d1ebea, rust&#95;public&#95;contract (ObservedStructure)
- evidence-137587143890ecda6319c53ca4047b39326547000ceb53c35ff0e31aa9f8a005: src/lib.rs:8-10, commit 6aa4b5147a7d8fa346cbd0964418a40433029e86, blob 2998d5cb360492c303447c7c78546fbba7d1ebea, rust&#95;public&#95;contract (ObservedStructure)
- evidence-952e11c242ddf5f57424a11afb54263029621b88f2f35a7b05eb3ce04c8429fd: src/lib.rs:1-1, commit 6aa4b5147a7d8fa346cbd0964418a40433029e86, blob 2998d5cb360492c303447c7c78546fbba7d1ebea, rust&#95;public&#95;contract (ObservedStructure)
- evidence-de19e3888a01a079d24484f3e91bc293f4e9b9dcab8279ba07a397b0e0b0c95e: src/lib.rs:1-1, commit 6aa4b5147a7d8fa346cbd0964418a40433029e86, blob 2998d5cb360492c303447c7c78546fbba7d1ebea, component&#95;source&#95;presence (ObservedStructure)


# High-Level Design

Commit: cdada5704d9fe903398d4354b50bb13cbad6c258  
Design: design-f1a7d00886da88850466b769f73bcc2462254911cd5aeb07526f73a84fcf275c  
Generator: csb-hld-rust-static-v3  
Scope: public-scope-822ac8eb09dbc89ae029fdc92ffdf51fa7bdd1c42da8cb01057a952a657a9f47  
State: AwaitingConfirmation

The static profile is Rust public declarations, explicit package dependencies, schema artifacts and static deployment configuration; runtime behavior unverified. User assertions remain separate from source observations. This is not runtime verification.

```mermaid
flowchart LR
  na28196afeade45caed3171895fa03c044528c247d3d48e4013bd2bb4c37cb4ef["src"]
```

## identity


## system context

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## components

### src

- source&#95;presence: Selected source or manifest observed at this exact commit (ObservedStructure; evidence evidence-8f4c157c5d94c508bfffa846eff1fb45a52ed760509ec97a859e589a11205087)
- Unknown: 1 bounded native analysis limitations; static coverage is incomplete
- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## interactions

### OrderService

- public&#95;signature: pub struct OrderService&lt;G&gt;{gateway:G,} (ObservedStructure; evidence evidence-8f2389525cccd5e1ad69f56280b36455e4dc6fad00e3c9cd8004638f198b4a11)
### place&#95;order

- public&#95;signature: pub fn place&#95;order(&amp;self,amount:u64)-&gt;bool (ObservedStructure; evidence evidence-5172cfe829d2749babf2e38f9883395f934d1bbcd0d15d7c274d0d71778a6d4a)
### new

- public&#95;signature: pub fn new(gateway:G)-&gt;Self (ObservedStructure; evidence evidence-3154cfa4b71236031a1b231ab2ea28f44f051b48d8a8612da1090179aaedaf82)
### PaymentGateway

- public&#95;signature: pub trait PaymentGateway{fn charge(&amp;self,amount:u64)-&gt;bool;} (ObservedStructure; evidence evidence-08596951613e175b0c383a96af9230980e5ba24480b6ca21af3fdae37fe71282)
- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## data ownership

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## deployment

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## constraints

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## major flows

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## review state

- Unknown: 1 bounded native analysis limitations; static coverage is incomplete

## Source evidence

- evidence-08596951613e175b0c383a96af9230980e5ba24480b6ca21af3fdae37fe71282: src/lib.rs:1-3, commit cdada5704d9fe903398d4354b50bb13cbad6c258, blob 4866dd3401855d840d50a4ec76e9d765689f4b65, rust&#95;public&#95;contract (ObservedStructure)
- evidence-3154cfa4b71236031a1b231ab2ea28f44f051b48d8a8612da1090179aaedaf82: src/lib.rs:10-12, commit cdada5704d9fe903398d4354b50bb13cbad6c258, blob 4866dd3401855d840d50a4ec76e9d765689f4b65, rust&#95;public&#95;contract (ObservedStructure)
- evidence-5172cfe829d2749babf2e38f9883395f934d1bbcd0d15d7c274d0d71778a6d4a: src/lib.rs:14-19, commit cdada5704d9fe903398d4354b50bb13cbad6c258, blob 4866dd3401855d840d50a4ec76e9d765689f4b65, rust&#95;public&#95;contract (ObservedStructure)
- evidence-8f2389525cccd5e1ad69f56280b36455e4dc6fad00e3c9cd8004638f198b4a11: src/lib.rs:5-7, commit cdada5704d9fe903398d4354b50bb13cbad6c258, blob 4866dd3401855d840d50a4ec76e9d765689f4b65, rust&#95;public&#95;contract (ObservedStructure)
- evidence-8f4c157c5d94c508bfffa846eff1fb45a52ed760509ec97a859e589a11205087: src/lib.rs:1-1, commit cdada5704d9fe903398d4354b50bb13cbad6c258, blob 4866dd3401855d840d50a4ec76e9d765689f4b65, component&#95;source&#95;presence (ObservedStructure)


# Static LLD detail

Entry: lld-entry-aeb73b85fa090a7a14ae6406c656f22a0663322bee159ab79700d8bd2b6d8e59
Commit-qualified source: src/lib.rs:2-2

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["function · charge"]
  c0["parameter · &amp;self"]
  declaration --> c0
  c1["parameter · amount"]
  declaration --> c1
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-babd56f95221baf02771bb652cd52365fa0903c9c203f2990da8173f27a9eb19
Commit-qualified source: src/lib.rs:4-6

Runtime and call effects are not verified.

```mermaid
flowchart TD
  n0["entry · Function entry"]
  n1["exit · Function result / return"]
  n2["value · Self"]
  n3["tail_result · Implicit function tail result"]
  n0 -->|"next"| n2
  n2 -->|"next"| n3
  n3 -->|"tail result"| n1
  classDef unknown fill:#30271b,stroke:#b78d46,color:#eee3cf
```


# Static LLD detail

Entry: lld-entry-d2d3c64c411d9b11b6379a26288630f4cafcc3c93432396fda0687c0f7fa6a10
Commit-qualified source: src/lib.rs:8-10

Runtime and call effects are not verified.

```mermaid
flowchart TD
  n0["entry · Function entry"]
  n1["exit · Function result / return"]
  n2["value · self"]
  n3["operation · self.process_payment"]
  n4["value · amount"]
  n5["call · Call self.process_payment · target/effect unresolved"]
  n6["tail_result · Implicit function tail result"]
  n0 -->|"next"| n2
  n2 -->|"next"| n3
  n3 -->|"next"| n4
  n4 -->|"next"| n5
  n5 -->|"next"| n6
  n6 -->|"tail result"| n1
  classDef unknown fill:#30271b,stroke:#b78d46,color:#eee3cf
```


# Static LLD detail

Entry: lld-entry-369b37d367b7741df3c3ffad25b87c0e6196d238a8c80663fed12cbf17a8bcab
Commit-qualified source: src/lib.rs:10-12

Runtime and call effects are not verified.

```mermaid
flowchart TD
  n0["entry · Function entry"]
  n1["exit · Function result / return"]
  n2["value · gateway"]
  n3["operation · Self &#123; gateway &#125;"]
  n4["tail_result · Implicit function tail result"]
  n0 -->|"next"| n2
  n2 -->|"next"| n3
  n3 -->|"next"| n4
  n4 -->|"tail result"| n1
  classDef unknown fill:#30271b,stroke:#b78d46,color:#eee3cf
```


# Static LLD detail

Entry: lld-entry-10e916143d7bef0321bbe230ae362692e879fce0d4495010a1fc65da33ec4cd3
Commit-qualified source: src/lib.rs:12-14

Runtime and call effects are not verified.

```mermaid
flowchart TD
  n0["entry · Function entry"]
  n1["exit · Function result / return"]
  n2["value · amount"]
  n3["value · 0"]
  n4["operation · amount &gt; 0"]
  n5["tail_result · Implicit function tail result"]
  n0 -->|"next"| n2
  n2 -->|"next"| n3
  n3 -->|"next"| n4
  n4 -->|"next"| n5
  n5 -->|"tail result"| n1
  classDef unknown fill:#30271b,stroke:#b78d46,color:#eee3cf
```


# Static LLD detail

Entry: lld-entry-8578a4bb78a6b532d29c8f101e80b2787a838527021b6d4d02466827d32c2835
Commit-qualified source: src/lib.rs:14-19

Runtime and call effects are not verified.

```mermaid
flowchart TD
  n0["entry · Function entry"]
  n1["exit · Function result / return"]
  n2["value · amount"]
  n3["value · 0"]
  n4["operation · amount == 0"]
  n5{"condition · amount == 0"}
  n6["value · false"]
  n7["return · return false"]
  n8["join · Conditional join"]
  n9["value · self"]
  n10["operation · self.gateway"]
  n11["operation · self.gateway.charge"]
  n12["value · amount"]
  n13["call · Call self.gateway.charge · target/effect unresolved"]
  n14["tail_result · Implicit function tail result"]
  n0 -->|"next"| n2
  n2 -->|"next"| n3
  n3 -->|"next"| n4
  n4 -->|"next"| n5
  n5 -->|"true"| n6
  n6 -->|"next"| n7
  n7 -->|"return from this region"| n1
  n5 -->|"false"| n8
  n8 -->|"next"| n9
  n9 -->|"next"| n10
  n10 -->|"next"| n11
  n11 -->|"next"| n12
  n12 -->|"next"| n13
  n13 -->|"next"| n14
  n14 -->|"tail result"| n1
  classDef unknown fill:#30271b,stroke:#b78d46,color:#eee3cf
```


# Static LLD detail

Entry: lld-entry-667560d5791343c5787af0366953bf8f815b9e11e1d7bc44917f676e8e064e66
Commit-qualified source: src/lib.rs:1-3

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["trait · PaymentGateway"]
  c0["function · charge"]
  declaration --> c0
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-037d8d47757eef7c006c01b79d476469436fed5607b031c601d3b21d61cf24bf
Commit-qualified source: src/lib.rs:1-15

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["file · src/lib.rs"]
  c0["struct · OrderService"]
  declaration --> c0
  c1["function · new"]
  declaration --> c1
  c2["function · place_order"]
  declaration --> c2
  c3["function · process_payment"]
  declaration --> c3
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-852498006498e32d21284fcb652627c25f03ea3d9bc2160cb2b546bd6c627a96
Commit-qualified source: src/lib.rs:1-20

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["file · src/lib.rs"]
  c0["trait · PaymentGateway"]
  declaration --> c0
  c1["struct · OrderService"]
  declaration --> c1
  c2["function · new"]
  declaration --> c2
  c3["function · place_order"]
  declaration --> c3
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-f587b348959daca55611c86355666a8736516737eaf7273428586f94fbd51fde
Commit-qualified source: src/lib.rs:2-2

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · &amp;self"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-95492d3e3008a728741b2d0539c37be32dfbc55e1626af2173436310a142ef6f
Commit-qualified source: src/lib.rs:2-2

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · amount"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-aababc723ef9fdf0c851dee557bfface4228c00b4837f2efbb159d6290fa07af
Commit-qualified source: src/lib.rs:1-1

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["struct · OrderService"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-4326f92aab96cfafa1522a413d24a4555f63e0c7f774c5bfd38b2f6877070c1e
Commit-qualified source: src/lib.rs:5-7

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["struct · OrderService"]
  c0["field · gateway"]
  declaration --> c0
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-ed9c9d13bee6043d94f5e58298ab930a76703015a6c1ba6034de3a71e0dd1227
Commit-qualified source: src/lib.rs:6-6

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["field · gateway"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-251f762dc4e1ce22dba9ac6a9c9cdf66b05a1587fd204363f1c6da629ac61594
Commit-qualified source: src/lib.rs:8-8

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · &amp;self"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-51562b1b24622c99f61bfb16d521469ef719fd4bd4a6d463704acddf41f06607
Commit-qualified source: src/lib.rs:8-8

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · amount"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-0cd866109bf1c55fdf80b1bff7d7e0bc464ed0916686e8e5727a4150e7f63bcc
Commit-qualified source: src/lib.rs:10-10

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · gateway"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-247e55c7c05120858b07feab56d0c720e58c75d51d68db5b92c9e51d681e2c85
Commit-qualified source: src/lib.rs:12-12

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · &amp;self"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-80b80cba73dd920d7cfbda7e8c49aa0c6ae0ac77cea16ab15df64bb931da5ce0
Commit-qualified source: src/lib.rs:12-12

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · amount"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-9680d86f0445dc012e4e53a5d20bfc64b7b337b5ab23433b148728597f148029
Commit-qualified source: src/lib.rs:14-14

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · &amp;self"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


# Static LLD detail

Entry: lld-entry-63efd27ef642ee0150d30f40c9705190f8ff2535fc434b43c53837083f9f5057
Commit-qualified source: src/lib.rs:14-14

Runtime and call effects are not verified.

```mermaid
flowchart TD
  declaration["parameter · amount"]
  note["Declaration structure only · select a function for local flow"]
  declaration -.-> note
```


HLD outcome: change_detected
LLD outcome: incomplete

- Call targets and runtime effects remain unresolved
- LLD inventory/structure has unsupported or deferred regions
- Some catalog correspondences remain ambiguous or unresolved
- Some published LLD details have incomplete local static coverage
