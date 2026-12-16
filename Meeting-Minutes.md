# Template
Date: DD-MM-YYYY
| Name        | Attendance? |
| --------    | -------- |
| Amal        | |
| Mia         | |
| Quinton     | |
| Alex        | |
| Steven      | |
| Pamela      | |
| Manel       | |
| Houda       | |
| Victor      | |
| Lilia       | |
| Stakeholder | |

Note taker: 

Notes:

Action items:

# Sept 29 - All-team
Date: 29-09-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y|
| Mia         | Y|
| Quinton     | Y|
| Alex        | Y|
| Steven      | Y|
| Pamela      | Y|
| Manel       | Y|
| Houda       | Y|
| Victor      | Y|
| Lilia       | Y|
| Stakeholder | n/a|

Note taker: Mia

Notes: 

**Branching / Git Workflow**
* main branch contains the stable version of the project
* One feature branch per task
* Unlike the mini-cap, we’ll use feature branches
* Once a feature is fully completed by the sub-team, merge the feature branch into the sprint branch
* Before merging, rebase the feature branch onto the latest sprint branch to avoid conflicts

**Tech Stack**
* Frontend: TypeScript + React
* Backend: Python + FastAPI
* Looked at Django, Flask, and FastAPI. Created a poll in "Discussions" to decide
* Machine Learning: Scikit-learn
* Database: Looked into PostgreSQL, created a poll to decide between SQL/NoSQL
* Testing: Pytest

**User Stories & Features**
* Discussed proposed features and user stories
* GitHub tasks will have labels corresponding to their feature
* User story document has been created; see Google Drive

**Documentation**
* All documentation tasks have been assigned and are to be completed by Tuesday October 6

Action Items:
*  Add explanations to the wiki for why each technology was chosen
*  Review the user story document and leave comments
*  Complete all Iteration 1 documentation tasks
*  Set up the development environment and update the README
*  Set up the frontend and add branch protection measures

# Oct 4 - Stakeholder
Date: 04-10-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y |
| Mia         |Y |
| Quinton     |Y |
| Alex        |Y |
| Steven      |Y |
| Pamela      |Y |
| Manel       |Y |
| Houda       |Y |
| Victor      |N |
| Lilia       |Y |
| Stakeholder |Y |

Note taker: Manel

Notes: 
- We walked through all the user stories with our PO to get feedback and approval
    - All existing user stories got approved
    - We also agreed with our PO to add the following:
        - Users can access the platform without creating an account (guest users)
        - Let users save projects as drafts before publishing them, with autosave so work isn’t lost
        - Let users group saved projects into folders and them with a search bar
        - Let users follow, save and enable notifications for a creator and/or a project
- Steven showed and explained a diagram he made of how the platform’s components would be related (this is not a UI prototype; it is more of a conceptual diagram)
<img width="735" height="586" alt="Screenshot 2026-10-04 at 10 45 26 PM" src="https://github.com/user-attachments/assets/c1380b59-2ff8-4348-b9d6-291b109b368f" />

Action items: No new tasks discussed during this meeting

# Oct 6 - All-team
**Date:** 06-10-2026

| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y |
| Mia         |Y |
| Quinton     |Y |
| Alex        |Y |
| Steven      |Y |
| Pamela      |N |
| Manel       |Y |
| Houda       |Y |
| Victor      |Y |
| Lilia       |Y |
| Stakeholder |Y |

Note taker: Houda

Notes:

### Iteration 2 Planning
- Reviewed outstanding tasks from the previous meeting.
- Reviewed the GitHub issue workflow and project board, including priorities and deadlines.
- Iteration 2 will focus on completing:
  - Epic 1: Authentication
  - Epic 2: Projects
- Iteration 3 will be used to re-evaluate the Iteration 2 approach and begin Epic 3.

### Sub-Team Assignments
- **Nova Team:** Authentication
- **Team 2:** Projects
- Each sub-team will divide tasks based on deadlines through their group chats before their next meetings.

### Designs
- Designs should be shared with the Product Owner as soon as they are ready instead of waiting for the next stakeholder meeting.
- Create:
  - One design showing a post with comments.
  - One design showing a discussion thread.

### Domain Model
- Victor made `Post` abstract and updated its name.
- Quinton asked whether `Feed` should remain; the team agreed to keep it.
- A one-to-many relationship between projects and users was discussed to support possible future collaboration.
- Amal confirmed the relationship with the Product Owner.

### Architecture Diagram
The following updates were agreed on:
- Make `Post` abstract and rename it to `Feed Item`.
- Remove `Tutorial`.
- `Feed Item` will compose `Comments`.
- Remove the `Discussion` module.
- Move `Comments` into the `Project` module.
- Update the project-user relationship based on the Product Owner's confirmation.
- Projects module: we talked about showing submodules in the diagram

### ER Diagram
- Alex will present the updated ER diagram for review.

Action Items
- Divide Iteration 2 tasks within each sub-team based on deadlines.
- Complete the agreed architecture diagram updates.
- Review the updated ER diagram.

# Oct 13 - All-team
Date: 13-10-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y |
| Mia         |Y |
| Quinton     |Y |
| Alex        |Y |
| Steven      |Y |
| Pamela      |Y |
| Manel       |Y |
| Houda       |Y |
| Victor      |Y |
| Lilia       |Y |
| Stakeholder |N/A |

Note taker: Quinton

Notes:
### Team Organization
- Alexandre joins team2
- Add discussions channel in discord to notify members about GitHub Discussions
### Roadmap
- Continue making it and stick to the deadlines.
### Agile Planning
- Moving forward, estimate effort in units of hours it will take to complete a task (do this by commenting under issue). 
- Once completed, comment the actual time it took in units of hours.
### Documentation
- Update documentation and diagrams in Wiki when necessary. Might create a new subsection for changes made (TBD).
CI/CD
- Create coverage checking, run tests, add linter formatting (ASAP).

Action items:
- Create channel for discussions announcements
- CI/CD set up
- Regenerate logo

# Oct 18 - Stakeholder
**Date:** 18-10-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y |
| Mia         |Y |
| Quinton     |Y |
| Alex        |Y |
| Steven      |Y |
| Pamela      |Y |
| Manel       |Y |
| Houda       |Y |
| Victor      |Y |
| Lilia       |Y |
| Alexandre   |N |
| Stakeholder |Y |

Note taker: Victor + Amal

Notes: 
- Discussed deployment plan. We are aiming for an alpha release, but there is openness to go further depending on how the release goes.
- Clarity in the design could be improved
   - Change contrast (color is not clear between background and sections)
   - Toggle is ambiguous. Solution: add text or change the color to green
   - Projects tabs needs to be clarified 
   - Text size is small for people with bad vision. Solution: Accessibility mode? Website zoom %? Bigger font?
   - Discussed other impairments (example blindness), but decided it is not our target audience.
- Navigation/Flow of app
   - Keeping track of which page you are on (especially if have multiple pages to complete one task) might be hard for less tech-literate people
   - Top navigation bar current options not clear (projects, community, explore)
        - Discussed relevancy of the community tab. Solution: not to keep
        - Projects should be MY projects
        - Discussed possibility to have featured projects as a tab, it would be similar to the explore tab, but a more focused algorithm to have projects tailored to you. Solution: could be confusing to users and risk of duplication.

# Oct 21 - All-team
**Date:** 21-10-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y |
| Mia         |Y |
| Quinton     |Y |
| Alex        |Y |
| Steven      |Y |
| Pamela      |Y |
| Manel       |N |
| Houda       |Y |
| Victor      |Y |
| Lilia       |Y |
| Alexandre   |Y |

Note taker: Pamela + Amal

Notes: 
- Divided the rest of the tasks related to documentation and the wiki.
- Discussed plan for iteration 3: 
    - Slow down on programming, pivot towards testing and documentation a bit more.
    - Team Nova handles Team2 PR reviews + usability testing
    - Team2 will handle coding for Epic 3 + will have more in depth conversation on understanding of tasks
- Clarified and explained how to link tasks and PRs properly. Also, showed a standard PR template to be adapted by the whole team
- Create a standard structure for frontend files
- After comments/feedback from the team, we are going to use the old branching system that the team is used to:
<img width="500" height="500" alt="branch plan" src="https://github.com/user-attachments/assets/711b5fc7-3b9d-4b31-9231-52555a93b529" />

# Oct 27 - All-team
**Date:** 27-10-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y |
| Mia         |Y |
| Quinton     |Y |
| Alex        |Y |
| Steven      |Y |
| Pamela      |Y |
| Manel       |Y |
| Houda       |Y |
| Victor      |Y |
| Lilia       |Y |
| Alexandre   |Y |

Note taker: Alex

Notes:
- Ensure we are not affected by recent Node.js vulnerability
- Sprint-1 branch to be merged to main after meeting.
- Convention for iteration branches will be to name them Iteration-# instead of Sprint-#. (View previous diagrams)
- Duplicate issues and acceptance criteria were looked at by Team2. Need to be noted in Github.
- Team2 will only be doing user story 15 and 18 this iteration since it’s not realistic to be done before iteration deadline. If ever we have good pace then go for other USs.
- Team Nova: More discussion to be had on the usability testing tool.
- Changes in project board: New column for acceptance tests. Be mindful of moving tasks to proper state!
- Everyone must get screen recordings of user stories and add to acceptance test + US on GH. How to divide? (There are 11): Everyone pick one themselves by assigning Github tasks.
- Reminder: add issue number to commit messages for github to link the two.
- Team Nova will update Figma designs to match stakeholder feedback.
- E2E testing: 
    - Houda is spokesperson 
    - Everyone needs to add to Github discussion on E2E testing to suggest tools and such.
- How do we handle project update visibility: Victor suggested visibility of update is the same visibility as project. When publishing project, what happens to updates? We will start by just making all updates public at once if user selects the option to do so. He can also choose to make project public and some updates stay private. 
- Ensure we respect everything regarding to the life-long learning email sent by the professor.

# Nov 3 - All-team
**Date:** 03-11-2026

| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y|
| Mia         | Y|
| Quinton     | Y |
| Alex        | Y|
| Steven      | Y|
| Pamela      | Y|
| Manel       | N|
| Houda       | Y|
| Victor      | Y|
| Lilia       | Y|
| Stakeholder | Y|

Note taker: Lilia

Notes:

### GitHub related

* Include the task number in each PR title (e.g. #201: Update profile editor) and reference the related issue in a the PR description (e.g. Related to #201, Closes #201).

* Clean up your branches.

### Acceptance tests and contributions

* Add acceptance test proof by tomorrow night (November 4), before the PO meeting.

* Add your contributions to the Iteration 3 sheet.

### Team assignments and next steps

* Team 2 must complete US15 as well as work on US19 and bugs.

* Team Nova must finish usability testing and work on US 16.

* Amal will review progress and plan the next steps.


# Nov 4 - Stakeholder
Date: 04-11-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |N |
| Mia         |N |
| Quinton     |Y |
| Alex        |Y |
| Steven      | Y|
| Pamela      | N|
| Manel       | Y|
| Houda       | N|
| Victor      | Y|
| Lilia       | N|
| Stakeholder | Y|

Note taker: Manel

Notes:
- Went through completed US acceptance tests. All of them got approved, except the following which got partially approved:
  - AT 2.14
    - Partially accepted because the stakeholder suggested having a cancel button that also removes auto saved changes
  - AT 2.13
    - Partially accepted because we have a bug regarding the acceptance criteria “Maker can publish the draft when it is ready”
  - AT 2.11
    - Partially accepted because we agreed with the stakeholder that we would find a way to make it clearer to users what the difference between draft, active and completed is. 
    - Another question got raised: should we be able to edit a completed project? (will discuss during all-team meeting)
  - AT 1.6
    - Partially accepted because we still need to satisfy the acceptance criteria “User can see which creators they are following”
  - AT 2.12
    - Partially accepted because we were wondering if the date format should change for project updates; if we should use absolute date or relative date. We talked about two options that we will further discuss during our next all-team meeting:
      - Option 1: For recent project updates (ex: less than a week ago), we’d have relative dates and for older project updates (ex: more than a week ago), we’d have absolute date
      - Option 2: Always have relative date, and when hovering over it, we’d get the absolute date (like on Github)
- While going over AT 2.8, the question of categories and tags got raised; do we really need categories? (will discuss during next all-team meeting)
- The stakeholder asked us to add a “Forgot password” functionality 
- The stakeholder suggested to put the logo instead of “WAYWO” in the login page 
  - We agreed on making a design following her suggestion, and decide which looks better
- For US 20, the team still needs some confirmations, so we will discuss it during the next all-team meeting and then ask the stakeholder for feedback
- Showed the stakeholder 2 design options: (1) platform has a home page and a explore/feed page and (2) platform doesn’t have a home page 
  - She agreed that the homepage was good, but that for guest users, WAYWO should open onto the explore page instead of home page

Action items: 

Here is what we need to discuss during our next all-team meeting (w.r.t. this meeting):
- Should we have a cancel button that removes auto-saved changes as well? => Created bug [#256](https://github.com/WAYWO-capstone/WAYWO/issues/256)
- How can we make it clearer to users what the difference between draft, completed and active is? => Created bug [#258](https://github.com/WAYWO-capstone/WAYWO/issues/258)
- Should we allow users to edit a completed project? => Created bug [#258](https://github.com/WAYWO-capstone/WAYWO/issues/258)
- Which date format should we use for project updates (relative or absolute)? Need to discuss the two options options brought up during today's meeting => will be handled in the usability test
- Do we actually need categories? Or are tags enough? => taken care of in bug [#246](https://github.com/WAYWO-capstone/WAYWO/issues/246)
- Should we put the logo instead of "WAYWO" in the login page => Created bug [#259](https://github.com/WAYWO-capstone/WAYWO/issues/259)
- Go over US 20 to make sure we are all on the same page 


# Nov 10 - All-team
**Date:** 10-11-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        |Y|
| Mia         |Y|
| Quinton     |Y|
| Alex        |Y|
| Steven      |Y|
| Pamela      |Y|
| Manel       |Y|
| Houda       |Y|
| Victor      |Y|
| Lilia       |Y|
| Stakeholder |N|

Note taker: Mia

Notes:

Release demo/presentation: Amal, Alex, and Steven will do the recording

LLL requirements: 
- See the document in the drive (LLS BS)
- Everyone needs to create their own issue for it
- Don't forget the [LLL] tag!
- See the document in ‘Structure for SOEN490’ for instructions (Life-Long Learning tab)
- Not sure about overlapping issues; we could justify it

Roadmap:
- Excel sheet with all project info
- Ideal hours in the summary tab are related to the scale tab

Figma:
- Clean up your workspace, remove resolved comments
- Add relevant notes like in minicap
- Bug about logo on login page:
- Proposed compromise: Keep text only on the login page but change WAYWO font to the same as the font as the logo

Updates: everyone gave their updates for the work done so far, everyone is on track

E2E: each one of us will write a test at some point, make sure you have E2E up and running

PO meeting Sunday, user stories must be done by Monday

Fill out individual contribution before release deadline

Action items:

Everyone:
- Create an LLM issue
- Clean up Figma
- Set up E2E
- Fill out individual contribution before release deadline


# Nov 15 - Stakeholder
Date: 15-11-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y|
| Mia         | Y|
| Quinton     | Y|
| Alex        | Y|
| Steven      | Y|
| Pamela      | Y|
| Manel       | Y|
| Houda       | Y|
| Victor      | Y|
| Lilia       | N|
| Stakeholder | Y|

Note taker: Houda

Notes: 

Steven presented AT 2.12, AT 2.13, and AT 2.14, which had been partially approved during previous iterations.
- Presented video proofs.
- All three acceptance tests were fully approved by the PO.



Steven presented AT 3.15 (Add progress updates).
- All acceptance criteria were met.
- Approved by the PO.



Steven presented AT 3.20 (Chronological Updates).
- All acceptance criteria were met.
- Approved by the PO.



Steven presented AT 5.26 (Upload Project Files).
- All acceptance criteria were met.
- The stakeholder suggested adding a links section so users can include external resources, such as YouTube inspiration videos.
- A question was raised about whether a non-owner can add a resource to a project.
  - Alex confirmed that authentication is checked in the backend, so non-owners cannot add resources.
- Approved by the PO.



Discussed the login page design.
- The stakeholder initially preferred the option where the logo appears twice.
- The team had mixed preferences between the proposed designs.
- Amal preferred the option where "WAYWO" is displayed as text using the same font as the logo.
  - The stakeholder also liked this option.
  - The team decided on a design that balances the two preferred options: using the WAYWO text with the logo's font.
  - This option was selected.

Action items:

- Change the font of "WAYWO" on the login page to the font added to the selected design. (Steven?) https://github.com/WAYWO-capstone/WAYWO/issues/259
- Consider adding a links section for external project resources, such as YouTube videos, as suggested by the stakeholder.
- Create a discussion to vote and give opinions https://github.com/WAYWO-capstone/WAYWO/discussions/290


# Nov 17 - All-Team
Date: 17-11-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y |
| Mia         | Y |
| Quinton     | Y |
| Alex        | Y |
| Steven      | Y |
| Pamela      | Y |
| Manel       | Y |
| Houda       | Y |
| Victor      | N |
| Lilia       | Y |
| Stakeholder | N |

Note taker: Steven

Notes:
Discussed allowing users to switch a project status from “published” to “draft”:
- We don’t want to allow users to switch from published to draft

Brought up Houda’s discussion on adding a new links section, invitation for team members to vote
- Majority voted yes, see [discussion post](https://github.com/WAYWO-capstone/WAYWO/discussions/290)

For future PO meetings:
- proposal: one person taking meeting minutes, and another person opening tasks and discussions (or creating a to-do/action items list in the minutes), as opposed to one single person taking minutes, and Amal opening tasks after the fact
- A new issue type was created called “Improvement” for tasks that come up during PO meetings/post usability tests, so we don’t need to classify everything that shows up as a bug.

Everyone needs to open an LLL issue by tonight.

Iteration 5 planning
- US 31 (search projects) was originally in iteration 7, which is now moved to iteration 5; however, there’s a lot related to testing + improvements + work on deployment + US 16 (attach media), US 21 (preview projects)
- After discussion, we’re moving US 31 back to iteration 7 due to the already heavy workload of iteration 5

Reviewed iteration 6 issues given that it’ll be during finals season. The user stories revolve around resources, and are relatively tame, so no change.


Action items:

# Nov 24 - All-Team
Date: 24-11-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y |
| Mia         | Y |
| Quinton     | Y |
| Alex        | Y |
| Steven      | Y |
| Pamela      | Y |
| Manel       | Y |
| Houda       | Y |
| Victor      | Y |
| Lilia       | Y |
| Stakeholder | N/A |

Note taker: Quinton

Notes:

GitHub Discussions:
- Prompted team to vote for this [discussion](https://github.com/WAYWO-capstone/WAYWO/discussions/328).
- Cleared up the difference between draft and unpublished state: unpublished state would act as an archive for posts and would preserve comments and likes, while draft would not contain likes or comments since it was never yet posted.

New Tasks:
- Introduced two stories for Update Media submodule: [delete](https://github.com/WAYWO-capstone/WAYWO/issues/356) and [editing](https://github.com/WAYWO-capstone/WAYWO/issues/351) media.
- Decided to close the editing Update media user story since it is redundant (operation can be done just with delete and add)
- Discussed whether issue [#258](https://github.com/WAYWO-capstone/WAYWO/issues/258) should be added to this sprint. Decided to evaluate scope then decide.


Action items:
- Evaluate scope of [#258](https://github.com/WAYWO-capstone/WAYWO/issues/258)
- Close [#351](https://github.com/WAYWO-capstone/WAYWO/issues/351)

# Nov 29 - Stakeholder meeting
| Name        | Attendance? |
| --------    | -------- |
| Amal        | x|
| Mia         | x|
| Quinton     | x|
| Alex        | x|
| Steven      | x|
| Pamela      | x|
| Manel       | x|
| Houda       | |
| Victor      | x|
| Lilia       | x|
| Stakeholder | x|

Note taker: Victor

Notes:
- AT 1.6 fully accepted
- AT 2.11 fully accepted
- AT 3.19 fully accepted
- Keywords: Draft published active completed archived public private -> stakeholder confused with wording. Once explained it was clearer so no actions for now


Action items:

# Dec 1 - All-Team
Date: 01-12-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y |
| Mia         | Y |
| Quinton     | Y |
| Alex        | Y |
| Steven      | Y |
| Pamela      | Y |
| Manel       | N |
| Houda       | Y |
| Victor      | Y |
| Lilia       | Y |
| Stakeholder | N |

Note taker: Pamela

Notes:
### User Story Ownership
- Starting in Iteration 6, each user story (US) will have a designated owner responsible for:
    - Creating the associated tasks and ensuring they are assigned.
    - Monitoring the progress of the US throughout the sprint.
    - Ensuring all acceptance criteria are met.
    - Managing the associated acceptance test (AT) and adding the required proof.
    - Ensuring the US, AT, and associated tasks are in the appropriate columns on the project board.
    - Communicating progress and blockers to the team lead.
- One week into the iteration, US owners must communicate whether their respective user stories will be ready to present to the PO.
- Team leads will be responsible for managing which user stories should be completed per sprint and ensuring they are communicated at least one week before implementation begins.

### Pull Request Reviews
- PR approvals consisting solely of "LGTM" will no longer be accepted. They must add meaningful feedback or specify what was reviewed and validated.

### Iteration 6 Planning
- Team 2:
    - US 30 (Quinton's responsibility)
    - US 22 (Pamela's responsibility)
    - Testing tasks
- Team Nova:
    - US 28 (Lilia's responsibility)
    - US 29 (Houda's responsibility)
    - Deployment

### Branching and Testing Workflow
- Changes will be merged into the staging branch before being merged into main.
- The application must be tested in staging to ensure existing functionality is not broken.
- Once testing is completed and the application is validated, staging can be merged into main.

### Action Items:
- Everyone: Reminder to work on LLL goals

# Dec 8 - All-Team
Date: 08-12-2026
| Name        | Attendance? |
| --------    | -------- |
| Amal        | Y |
| Mia         | Y |
| Quinton     | Y |
| Alex        | Y |
| Steven      | Y |
| Pamela      | Y |
| Manel       | Y |
| Houda       | Y |
| Victor      | Y |
| Lilia       | Y |
| Stakeholder | N/A |

Note taker: Alex

Notes:
### AI Declarations
- Amal has opened a PR that updates the AI declarations.
- Everyone must review Amal's PR and update all of their associated files to match.

### Pull Request Reviews
- Review comments consisting solely of "LGTM" will no longer be accepted.
- When approving without requesting changes, reviewers must explain why the PR looks good and why it can be approved as is.

### User Story Ownership
- A US must not be closed until there is proof that all of its work is done.
- US owners must close their user stories before the iteration deadline.
- US owners must create the tasks for their user stories before the iteration in which the US is to be completed begins.

### Iteration 7 Planning
- User story owners:
    - US 23 (Mia's responsibility)
    - US 45 (Alex's responsibility)
    - US 31 (Steven's responsibility)
- Team Nova:
    - All improvements
    - Deployment
- Team 2:
    - Bug tasks
    - Testing tasks

### Action Items:
- Everyone: Review Amal's PR and update associated files for the AI declarations
- US owners: Create the tasks for Iteration 7 user stories before the iteration starts
- US owners: Close user stories, with proof of completion, before the deadline

# Dec 13 - Stakeholder
Date: 13-12-2026

| **Name**    | **Attendance?** |
| ----------- | --------------- |
| Amal        | No              |
| Mia         | Yes             |
| Quinton     | Yes             |
| Alex        | Yes             |
| Steven      | Yes             |
| Pamela      | No              |
| Manel       | Yes             |
| Houda       | Yes             |
| Victor      | Yes             |
| Lilia       | Yes             |
| Stakeholder | Yes             |

**Note taker:** Lilia

**Notes:**

PO reviewed and accepted the following user stories:

- AT 5.29 – Accepted
- AT 5.28 – Accepted
- AT 5.30 – Accepted
- AT 3.16 – Accepted
- AT 3.21 – Accepted
- AT 3.43 – Accepted
- AT 4.22 – Accepted

**Action items:**

- PO did not request any changes or further action.

# Dec 15 - All-team
Date: 15-12-2026

| **Name**    | **Attendance?** |
| ----------- | --------------- |
| Amal        | Yes              |
| Mia         | Yes             |
| Quinton     | Yes             |
| Alex        | Yes             |
| Steven      | No             |
| Pamela      | Yes              |
| Manel       | Yes             |
| Houda       | Yes             |
| Victor      | No             |
| Lilia       | Yes             |
| Stakeholder | Yes             |

**Note taker:** Manel

**Notes:**
- Alex, Mia and Manel are responsible for creating tasks for their assigned user stories (before Jan. 5th)
- Team Nova will mainly be responsible for improvements and team 2 will mainly be responsible for testing and bug fixing during next sprint

**Action items:**

- Alex and Manel: Creating tasks for their assigned used stories (Mia already created hers)