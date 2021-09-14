# Standup Meetings
The Lodestar team hosts standup meetings weekly on Tuesdays at 9:45am Eastern Time. These meetings give the team an opportunity to sync on current issues, implementations and status updates on the Lodestar roadmap.

Previous notes of these meetings are on HackMD and archived here for maximum visibility to our community: <br/>
[Previous 2021 Weekly Standups](https://hackmd.io/zgRBuRM_QTqkLC_sCsE6CA)

***
# September 14, 2021 Standup Meeting

## Updates
**Cayman**
- Gossipsub update: Getting old/late blocks. Screwed with our ability to get blocks.
    - Changed the way messages were being processed.
    - PR open 
- PR open to open more config abilities to be fully aligned with the spec
    - Ex. heartbeat interval

**Lion**
- Focusing on merge spec
- Late/Old Blocks:
    - Anything that comes in 2-3s will mess with the rewards & performance. 
- Random issues still persistent like gossipsub messages sometimes being received, processing to not processing.
- Prater nodes:
    - Memory issue still ongoing with Contabo servers
- PR: [Refactoring signaifanctly how gossip interacts with hex string data](https://github.com/ChainSafe/lodestar/pull/3118)
- Proof of Concept SSZ: Process attestations is very slow because of how we interact with the trie. To be done later. 
- [Added op pool for slashings and exits](https://github.com/ChainSafe/lodestar/pull/3134)

**Tuyen**
- Implementing gossip topic scoring params
- Will try to take a profile of what is causing the OOM issue 

**Gajinder**
- Cleanup on metrics for issue not found
- Testing new case library to see if it will work better
- Will continue with interoperability with other clients

**Afri**
- Organized Github Labels
- Preparing internal strategy for Lodestar for helping to allocate resources


## Additional Notes

- Gitcoin grant was stopped by ChainSafe, but we are still very much active but will not have a prescence in asking the community for financial donations.

- Triggering the POST route `/drop-state-cache` to drop the cache which drops `stateCache` cache size and `checkpointStateCache` makes a huge difference in memory. It proves that our memory issues come from the states.

- If the memory is too high, you should check `gc pause timerate`. If it's about 60-70%, everything starts to break down. Anything time sensitive starts to slow down. 

***

# September 7, 2021 Standup Meeting

## Updates
**Tuyen**
- Fixed the epoch process effective balance by increment (#3083)
- Lion to review and merge Persist invalid ssz objects (#3067)
- Unable to recreate Docker syncing issue (#3089). 
- Merged in improve getEffectiveBalances (#3065).
- Looking into other performance issues.

**Gajinder**
- PR Config API Interoperability with lighthouse (#3086):
    - Lion: More data required from performance tests to make decision
    - Lion: Should change casing to match specs?
    - Lion: SSZ doesn't care about casing. Just give it fields and it uses the fields. Pull the casing out of it.
    - Lion: Would like some research of the implications of doing this, definitely an option to explore.

**Lion**
- Infrastructure review: Cleaned up
- Concerning OOM behaviour error on Prater
    - Spikes from 2 to 6GB in a short period of time.
    - Node is not respecting the heap use limit at all
    - Issue with heap snapshots on Linux - anybody know how to get it to work? Tuyen can do it with macOS.

- Started the merge work
    - Types done, next is beacon chain functions.
    - Most complicated issue is interop with the eth1 chain

**Cayman**
- Monorepo merging
    - Nice to use learna directly 
    - Options: Independent versioning for packages?
    - Lion agrees with independent versioning
    - Lion: Why don't we copy what js-ipfs setup?
    - Issues: How to handle changelogs and github releases.
    - I'm gonna push something today to 
- Should we use new repo or overwriting existing SSZ/BLS libraries?
    - Lion: Name is important
    - Cayman: History is always kept. We can migrate other issues and try to pull them to the monorepo. 

**Phil**
- Priorities
    - Gitcoin grants for GR11
    - Hiring job description for 2 new engineers