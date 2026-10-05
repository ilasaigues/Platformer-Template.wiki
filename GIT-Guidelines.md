# Master > Develop > Feature/Bugfix
Any and all features and bugfixes should be implemented in a branch that comes off of Develop:
- Make a branch of off Develop, call it something understandable, like "feature/feature-name" or "bugfix/specific-bug-fix"
- Frequently check if new branches have been merged to Develop, and merge them to your branch to be as up-to-date as possible.
- In the case of conflicts, ask the responsible team member what the nature of the changes is, and if they can help resolve the conflicts. Worst case scenario, changes from Develop always should supercede those in feature/bugfix branches.
- When done, make a pull request and warn and tag the pertinent members of the team that the request is up for revision.
- When revised or enough time has passed, merge it to develop.
- DO NOT MERGE IT TO MASTER

# Master is for stable versions
Any changes made in develop are to be considered radioactive and unstable, even if tested in their corresponding feature branches. Collisions may occur that were not considered. When enough merges have been made to Develop and the state of the code is considered to be stable enough, a new pull request will be made from Develop to Master, specifying a new project version, and comprehensively listing all new changes since the last version.

Any and all release candidate builds should come from Master