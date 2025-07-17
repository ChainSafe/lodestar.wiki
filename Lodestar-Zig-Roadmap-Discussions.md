# Lodestar Zig Roadmap Discussions #1  (July 17, 2025)
Recording/Transcript: https://drive.google.com/drive/folders/1tXIxf_iOMGNLaIv1DRnUoWhLj3PERhDq?usp=sharing

## Topics

### Using zbuild declarative build wrapper
- Good fit for “vanilla” Zig libs (e.g. SSZ).
- Poor fit for target-specific code (hash-tree-root, BLST, Blast, Snappy bindings)
- Generates fallback build.zig/.zon, so easy to abandon if it becomes a problem
- Adopt zbuild for new or simple libs; avoid for native/asm or multi-arch code.
- Requires further issue discussion: https://github.com/ChainSafe/zbuild/issues/1

### First large integration target
- Prioritise making Beacon [`state-transition`](https://github.com/ChainSafe/state-transition-z) native; 
- Minimal JS ↔︎ Zig interface is a single process_block(state*, block_bytes) call
- Requires native Merkle-tree BeaconState + all epoch caches (proposer, committee, shuffling, etc.).
- Other consumers (gossip-validation, fork-choice, regen) must read these caches via bindings.
- Continue building native state-transition and cache structures; expose only required getters/setters first.
- Tuyen will finish cache implementation & add Zig spec-tests — est. 1 month for unit tests + 1 month for full spec-tests (optimistic timeline).

### Bun-Napi vs Bun-FFI layer Bindings
- Bun-FFI easier & familiar; risk of tying client to Bun runtime.
- N-API heavier but Node-stable; unknown performance until benchmarked.
- Large surface (≥5 k SSZ types) makes hand-written bindings infeasible → code-gen likely.
- Defer decision but must choose within ~2 months (by mid-Sep) or November-integration slips.
- Explore tiny PoC library in N-API to gauge DX & perf (no one assigned yet).
- Parallel task: Try to make Lodestar run under Bun today to unblock Bun-FFI testing.

### Performance Strategy
- Whack-a-mole vs Architectural Redesign
  - Hot-spot driven (“moles”) is practical, but may miss systemic wins (data-flow, thread layout).
  - After native state-transition lands we must re-profile; new bottlenecks unknown.
  - Use perf metrics to guide; re-evaluate design once native caches are in.
  - Add fine-grained metrics inside Zig state-transition for future profiling (no one assigned yet).

### Longer-term native modules
- Next unlocks: Fork-choice, Gossip validation, Block production.
- Rough vision diagram shows JS network & API workers around fully-native chain core ([see Vision document](https://hackmd.io/Ur4B56DSSHGag3taNSR3vg?view)): 
<img width="800" height="854" alt="image" src="https://github.com/user-attachments/assets/54cf90f4-4b86-4741-8c24-ddc01eccd012" />
- Thought experiment, not committed to yet. Focus resources on initial integration.

### Goals
- Bun integration running in Lodestar by November on-site meetup.
- Bi-weekly roadmap syncs will continue.