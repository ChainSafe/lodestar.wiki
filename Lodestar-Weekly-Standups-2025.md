The Lodestar team hosts planning/standup meetings weekly on Tuesdays at 3:00pm Universal Standard Time. These meetings allow the team to conduct release planning, prioritise tasks, sync on current issues, implementations and provide status updates on the Lodestar roadmap.

***Note that these notes are transcribed and summarized by AI language models and may not accurately reflect the context discussed.***

***

# Lodestar Standup 2025-01 (January 7, 2025)
Agenda: https://github.com/ChainSafe/lodestar/discussions/7326

## Planning/Discussions

### Strict Cadence for Releases

*   Implement stricter cadence for releases to prevent performance regressions from large accumulations of unreleased commits.
*   Proposed cadence: Close door to PRs on specific day (Friday), cut RC, deploy to beta group, review metrics and release after standup the following week.
*   Goal is to avoid situations like the recent accumulation of 97 PRs.

### Lodestar 1.25 Planning and PR Grooming

*   **Various PRs discussed. The following aimed for this specific release:**
    *   [Snappy Wasm](https://github.com/ChainSafe/lodestar/pull/6483) to be redeployed, observed and merged to unstable
    *   [refactor: update snappy frame decompress](https://github.com/ChainSafe/lodestar/pull/7333) to be included
    *   [feat: use subnet request mechanism for subnet sampling strategy](https://github.com/ChainSafe/lodestar/pull/7274) to be reviewed with Tuyen and Matt
    *   [refactor: use SubnetID type from CL spec instead of number](https://github.com/ChainSafe/lodestar/pull/7298) has merge conflicts. To be resolved by Nico
    *   [feat: implement EIP-7691 increase blob throughput](https://github.com/ChainSafe/lodestar/pull/7309) needs one more round of reviews. Needs to be merged for devnet-5 launch
*   Confirmed two-week cadence for releases; aim to deploy RC to beta group by end of week.

### FOCIL and PeerDAS

*   FOCIL project gaining momentum; need to assign lead and break down spec for implementation. 
    *    NC and Nico will take charge on this implementation
*   Spec itself is small. Changes to beacon node, validator, P2P and fork choice. Due for next breakout call January 15.
*   PeerDAS is high priority; need to get it working to avoid max blob count issues. Continue implementation and testing.
    *   Matt and Gajinder will take charge on this implementation. Tuyen in support role.
    *   Kurtosis configs and interop testing scheduled for two weeks from now.

### Pectra Devnet-5

*   Local testing via Kurtosis is ongoing, but no public spin-up yet. 
*   Builder flow will start being tested.
*   Focus on fixing bugs and ensuring stability before public release.

## Updates

### BlockOps Role

*   Closing role, shifting BlockOps role back towards software engineering focus.

### Zig Implementation of DiscV5

*   **Cayman:**
    *   Completed ENR encoding, decoding, signing, and verifying implementation in Zig.
    *   Will share work and findings with team soon.

### Zig BLS Library

*   **Tuyen:**
    *   Making progress on getting Zig BLS library operational.
    *   Expects to have good news to share next week.