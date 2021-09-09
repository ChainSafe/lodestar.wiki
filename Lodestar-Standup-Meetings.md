# Standup Meetings
The Lodestar team hosts standup meetings weekly on Tuesdays at 9:45am Eastern Time. These meetings give the team an opportunity to sync on current issues, implementations and status updates on the Lodestar roadmap.

Previous notes of these meetings are on HackMD and archived here for maximum visibility to our community: <br/>
[Previous 2021 Weekly Standups](https://hackmd.io/zgRBuRM_QTqkLC_sCsE6CA)

***

# Standup Meetings
The Lodestar team hosts standup meetings weekly on Tuesdays at 9:45am Eastern Time. These meetings allow the team to sync up on what updates they have and to coordinate work for the week. <br/>
[Previous 2021 Planning Meetings](https://hackmd.io/XBzvaQgMTyyMJuToWAEDjw)

***

# September 7 Standup Meeting
## Attendance
Cayman
Tuyen
Lion 
Gajinder
Phil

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