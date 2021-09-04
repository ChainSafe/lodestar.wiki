# Planning Meetings
The Lodestar team hosts planning meetings weekly on Fridays at 9:45am Eastern Time. These meetings allow the team to plan for the week, prioritise tasks and roadmap discussions related to Lodestar planning and outlook. <br/>
[Previous 2021 Planning Meetings](https://hackmd.io/XBzvaQgMTyyMJuToWAEDjw)

***

# Sept 3 Planning Meeting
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
- Lodestar will start doing 2 week sprint cycles aimed towards a 2 week release cycle. Issues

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