This page explains when work is considered **“Done”** in our project.  
Something is only “Done” when it meets **all the items** at the right level.


## Task Level (for each ticket going into `dev`)
- [ ] Code runs without errors and formatted consistently
- [ ] Unit tests added or updated (cover main logic, not every tiny detail)  
- [ ] Acceptance criteria in the story are satisfied  
- [ ] Errors handled in a clear way (no crashes, no sensitive info in logs)  
- [ ] Documentation updated (README, wiki)  
- [ ] CI (build + tests) passes  
- [ ] Code reviewed and approved


## Feature Level (when moving from `dev` -> `QA`)
- [ ] Integration tested with the rest of the system
- [ ] End-to-end flow works (Example: start trip -> stop trip -> export report)  
- [ ] Meets non-functional requirements
- [ ] Privacy and security basics verified
- [ ] UX checked (empty states, error states, normal flow)  
- [ ] Feature documentation page in wiki is updated  


## Release Level (when preparing `QA` -> `main`)
- [ ] Regression tested on supported devices  
- [ ] Release notes written in Releases markdown page(what’s new, what’s fixed, known issues)  
- [ ] Version number updated and tagged (`vMAJOR.MINOR.PATCH`)  
- [ ] Branches back-merged: `main` -> `QA` -> `dev` (when needed)
