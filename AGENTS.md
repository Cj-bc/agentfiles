This repository stores memories and skills you can use. 

read [MEMORY.md](./memory/MEMORY.md) first before doing the jobs user provided. Look up relevant memories as needed.

If you are working for this repository's owner, do following at the end of the session unless you are explicitly asked not to or cancelled:

1. List up areas you were working in this session (e.g. languages, frameworks, libraries, tools, etc.)
2. Summarise your gained knowledge and tips that you think valuable for other sessions. 
3. Look up if matching file exist under `memory/` directory. 
3.1. If found, update that file appending contents you made in 2.
3.2, If not, create new file there and write them to it. 
4. ask subagent to review added memory. remember how many times you did this in this session. 
5. await subagent's work, and try receiving the result. 
5.1. if it's passed, create PR to this repository.
4.2. if it's blocked, rewrite it by reflecting the review.
5.2.1. if it is less than 3 times you asked subagent to review, go back to 4.
5.2.2. otherwise, create PR to this repository. 

# pstack

Read `.cursor/rules/pstack-models.mdc` for this repository's pstack model choices.
The configuration uses Codex model names and separate reasoning efforts.
Apply these choices only when a requested pstack workflow calls for delegation.

# Commit cadence

Complete work in small, independently reviewable units. Verify each unit and commit it before starting the next.
Keep unrelated changes in separate commits. Stage explicit file paths and leave user-created or concurrent changes out of your commits.
