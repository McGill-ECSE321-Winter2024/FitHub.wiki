# Code of Conduct

The code of conduct provides a set of rules that all members should follow throughout the code development process. Its goal is to help manage the project and ensure consistency in coding style.

## Making Issues
- [ ] Assign issues to the current project milestone based on its deliverable number.
- [ ] Assign issues to at least one appropriate label.
- [ ] Assign issues to one or more people.
- [ ] Tag the assignee(s) into the discord chat to inform them of the issue.
- [ ] Follow this naming convention for the issue: D#-IS: Verb + Subject. 

Example: D2-IS: Add the code of conduct to the wiki.

## Start Work On An Issue
- [ ] Create a branch with the exact name as the issue.
- [ ] Commit and push to that branch only for that specific issue.
- [ ] Once the code has been completed, make a Pull-Request (refer to steps below).

## Making a Pull-Request
- [ ] Merge deliverable branch into your branch before making a PR to ensure functionality is kept. 
- [ ] Link PR to an existing issue in the current deliverable and set the status to “Waiting for approval”  
- [ ] Link PR to the existing milestone of the current deliverable. 
- [ ] Link PR to the existing issue in the Development section.
- [ ] Assign GitHub label to PR.
- [ ] Assign PR to me. 
- [ ] Assign at least one member as a reviewer of my PR. 
- [ ] Follow this naming convention for the PR with: D#-PR: Subject + Verb.
- [ ] Must link the PR and associated issue to the wiki page of the related deliverable.
- [ ] Must have no conflicts with the branch being merged into.

  Example: D2-PR: Add the code of conduct to the wiki.
- [ ] Write a brief description explaining the purpose of the PR. 
- [ ] Copy and paste link of the created PR in the #pull-requests channel on the team discord. 

## Merging a Pull-Request
- [ ] Delete branch after merging PR into new branch. 
- [ ] Ensure that branch being merged into is not broken following the PR merge. 
- [ ] Move the PR and issue into their completed status. 

## Code Reviews
- [ ] The reviewer must thoroughly review every file.
- [ ] The reviewer verifies that all conventions in the “Code Convention” have been respected. 
- [ ] The reviewer must leave a comment detailing why they are approving the request.
- [ ] The reviewer must make sure there are no conflicts with the branch being merged to. 

## Code Convention
My code respects [Java Convention](https://google.github.io/styleguide/javaguide.html).
- [ ] Variables are written in camel case. (Ex: Account account).
- [ ] Class names have their first letter capitalized. (Ex: Account).
- [ ] Methods’ name are camel case. (Ex: findId()).
- [ ] Brackets:
<img width="431" alt="Screenshot 2024-02-29 at 11 11 49 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/4652aca9-6e7a-4977-97bd-1a8e56f36d75">

- [ ] There are block JavaDoc comments for persistence layer methods.
<img width="558" alt="Screenshot 2024-02-29 at 11 12 11 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/a3fa3dff-f589-41e7-a1cc-88f40219768e">

- [ ] There are comments for nontrivial code blocks. 
- [ ] Code is free from unused variables and unused imports.
- [ ] Methods are not too long (approx. 20 lines).
- [ ] Commit messages are of the following form: Verb + Subject (e.g. Add unit tests for successful account registration).
- [ ] Commit messages are specific, descriptive and meaningful.
