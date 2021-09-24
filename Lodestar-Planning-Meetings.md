# Planning Meetings
The Lodestar team hosts planning meetings weekly on Fridays at 9:45am Eastern Time. These meetings allow the team to plan for the week, prioritise tasks and roadmap discussions related to Lodestar planning and outlook. <br/>
[Previous 2021 Planning Meetings](https://hackmd.io/XBzvaQgMTyyMJuToWAEDjw)

***
# September 24, 2021 Planning Meeting

## Updates

**Tuyen**
- Big refactor this week. Lion to review Range sync PR.
- Tried fix locally and able to sync to head
- Validator double vote issue:
    - If running docker on different networks, validator db is always fixed so it makes an invalid attestation double vote when switching from one network to another (#3219)
    - getAttesterDuties should throw error instead of returning unreliable duties when head epoch is behind (#3242)
- PR open for adding unknown block sync metrics to Grafana (#3244)
- Improve the way we processs attestations in the block (#3084)
- Unknown block sync 

**Gajinder**
- Feedback changes for declarative case, case mapping in SSZ.
- getState investigation: not printing data in metrics
    - Once we get data, we can decide then to separate
- G2 issue that was raised by EF
- False positive for 4 validator processes calling the same beacon node at the same time. It was 4 validators calling the same beacon node at the same time. (#3201)
    - How is this impacting the performance? 
    - Included recommendations
- Investigating BlocksByRange (#2556) and Backfill issues (#2637).

**Phil**
- Monday will be speaking with ChainSafe hiring to further define goals for hiring 2 core devs.
- Looking to schedule interviews in mid-October.

## Additional Notes

- Gajinder: Do you find the testnet updates meaningful?
    - Phil: For me, yes as it does allow me to compare what I'm seeing locally to our other nodes.
    - Any feedback from other team members?


***

# September 17, 2021 Planning Meeting

## Updates
**Cayman**
- [Fix gossipsub concurrency of processing pubsub rpc messages.](https://discord.com/channels/593655374469660673/605818244036821012/888426256742371418)
- an merge two discv5 PRs and release
- Next up: Forkable light client that can sync up to the head
- Still working  BLS monorepo, hiccup with dependencies.

**Lion**
- Greg's nodes are doing 100% right now according to beaconcha.in. Getting everything right on the head.
- How do our nodes perform in bad environments is the next step.
- Node is stable so focused on the merge
- 5 out of 7 items implemented
    - Types, forkChoice, forkProcedure and stateTransition.
    - BlockReduction is currently being worked on
    - Small update on P2P layer and should be good to test. 

**Tuyen**
- Gossip block issue 
    - Validator is still voting for the incorrect head
- Fixed the heartbeat in gossip regarding the routing issue 
- Improving processing. 3x improvement and 5-7x improvement in Altair
- Removing balanceList proxy in Lodestar

**Gajinder**
- Did some metrics dashboard cleanup 
- Draft PR for exemplar check via jsonpath inspection of our lodestar.json config for grafana dash (had thought we can use jsonpath for doing more validation later on plus its more semantic and meaningful), however will incorporate lion's feedback on doing it via simple regex 3. 
    - Thought over and suggested a container type declaration signature for providing casingMap with couple of optimization paths.  Will try to push this one out over the weekend.

**Phil**
- Node Setup Article publishing on Monday

**Afri**
- Shared strategy structure approach to Lodestar 
- We are not running all consensus spec tests
- Which tests are available
    - In consensus-specs repo there is for called test/formats
- Created gist

## Additional Notes

- Lion: What we accept as params in beacon state transition is:
    - beaconState
    - cacheBeaconState
    - epochContext

What we should do in the future is accept a tree view of the beacon state type and that's it. Not the beacon state and epoch context.

## Milestones and Priorities

### Highest Impact Node Issues
1. Validator monitor metrics: 20-30% we are missing the head
2. Haven't been able to propose blocks

#### Cayman Goals
- Light client sync coordination and demo update

#### Lion Goals
- Completing the merge

#### Tuyen Goals
- Keeping the node stable


***

# September 3, 2021 Planning Meeting
## Updates
**Cayman**
- **Never shrink your root partition** 
- Implementation notes distributed to the telegram chat.
- Nothing yet from Terrence. Feedback from Alex. Take the document and make it more spec-focused. We can mold the endpoints to libp2p.
- Consensus spec into the ethereum p2p network.
- Put up some PRs for SSZ & BLS monorepos.

**Lion**
- 60-70% less size on memory consumption
- Closing issues, overall maintenence - reviving some PRs
- Moving towards the merge.

**Tuyen**
- Error starting docker resolved with fix on libp2p dependencies
- Investigating errors from deserializing weak subjectivity state. Related to larger issue of invalid state root #3066 

**Gajinder**
- PR to extend the case transformation in container data fill. Needs review.
- Removing e2e failing tests on PR [no default read of the configFile and paramsFile, persistence of these files removed](https://github.com/ChainSafe/lodestar/pull/3073) 

**Afri**
- Docker issue is fixed: Images are in the correct version.

## Additional Notes
- [Lodestar Zenhub board](https://app.zenhub.com/workspaces/eth20-5c46babc258a903ed6f71597/board?repos=138313497) has been cleaned and updated with proper sorting
- Lodestar will start doing 2 week sprint cycles aimed towards a 2 week release cycle.

Discussion:
- Lion: Invalid state root, is that across all nodes?
- Lion: Should we release v0.30.0?
- Tuyen: I'm not confident to release without fixing it

Recommendations from Afri for longevity of the project:
- Breaking up the monorepo to allow for more modular deployment
- Break release cycle of different modules from the main client = better way to evaluate each module's state.
- Pedantic on all module dependencies\
- Dependency bot seems overwhelmed from complexity of the monorepos
- Refactoring or rewriting towards more stable releases
- Allocate more resources to this team.

## Milestones and Priorities

**Priority 1:  [Light Client Initiative](https://github.com/ChainSafe/lodestar/issues/2986)**
Purpose: To lead and improve light client demo capabilities.
- [Light Client API standardization #3079](https://github.com/ChainSafe/lodestar/issues/3079)
- [Reorg-capable light client #3078](https://github.com/ChainSafe/lodestar/issues/3078)
- [Light client integration into p2p network #3077](https://github.com/ChainSafe/lodestar/issues/3077)
- Draft PR for Eth2 API spec repo when spec ready
- LC Demo: Add link to our LC Discord channel on the demo
- LC Demo: Add node protection so that user doesn't kill it accidentally 
    
**Priority 2: [Implement Merge Spec + Spec Tests](https://github.com/ChainSafe/lodestar/issues/3076)**
Purpose: To prepare Lodestar for The Merge interop with other clients.
- Implement state transition
- Implement block production
- Implement networking updates
- Implement ExecutionEngine via REST
- Test interop with Geth Catalyst

**Priority 3: [The Road to Stability](https://github.com/ChainSafe/lodestar/issues/3036)**
Purpose: Tighten up internal rules and QA to stabilize production builds and ensure they are safe for release every push.
- Continuous production deployment of Lodestar 
- Monitoring + Notification system to alert when code doesn't work in production
    - Setup a server and use watchtower to redeploy on every commit.
    - Setup graphana to hook up in Discord and pick out some metrics that can alert us.
    - PM will continuously monitor 

**Priority 4: Lodestar Team Expansion**
Purpose: To find motivated, talented and eager engineers to join the Lodestar team. Ideally 1-2 more full-time engineers.
- Brainstorm technical assignment for candidates
- Create job description + posting under ChainSafe
    - Not mentioning blockchain may help with candidate search
    - Strong emphasis in proficiency with Typescript
    - Experience in complex distributed systems (networking, nodejs)
    - Cryptography (nice to have)
    - Security (nice to have)
    - If not experienced with open-source - we need strong communication skills 
    - Takes initiative, self-starter, accountable
- Having an active presence in non-blockchain communities such as TypeScript, JavaScript circles.
- Further advance community building initiatives with articles, tutorials, guides, etc.
- Look into furthering the process for an Apprenticeship Program.