# Contractor Estimation - Assumptions

> **Contractor Estimation Methodology:** Contractor estimates are calculated by multiplying the total estimated development hours for an iteration by a fixed hourly contractor rate of **$50 CAD/hour**. Since actual hours worked are not tracked, calculations are based on the ideal hours estimated for each task. This rate is used consistently across all iterations and releases to ensure comparable estimates. The selected rate is a hypothetical benchmark informed by software development contractor rates in Montreal. These figures represent estimated contractor costs rather than actual expenses, as this is an unpaid university project.

**Estimated Contractor Cost = Total Estimated Hours × $50 CAD/hour**

---

# Release 1
## Overall Summary 
Release 1 (iterations 1 to 4) delivered the core of WAYWO: accounts, project management, progress updates with history, problems and solutions, and file uploads. The team completed 135 USP, an average velocity of 45 USP per iteration, despite losing a member and working through midterms. It also improved how the team works, with simpler branching, a PR template and CI checks.

## Iteration 1

### Velocity and Contractor Estimate

**Iteration Focus:**

This iteration focused on setting up the codebase environment as well as complete any necessary documentation. 

**User Stories and Completion:**

N/A

**Project Velocity after Iteration 1:**

As these tasks related mostly to technical setup and documentation, no story points were assigned. Thus, no velocity can be calculated.

**Deferred Work:**

No tasks were deferred to the next iteration.

**Additional Work:**

No additional tasks were added during this iteration.

**Contractor Estimation:**

No ideal time was estimated this iteration. Therefore, contractor estimation cannot be calculated.

### Retrospective

#### What Went Well?
Everyone got the backend and frontend running. The documentation was in place before coding started, and it was useful once implementation began. The domain model diagram and architecture gave the team a shared picture of the data to build on and the structure of the project.

We decided to split the group into two full-stack teams. Each team takes on a feature from database to the UI, so that a user story can stay within one team and does not have to wait on a separate team to finish the other half. 

#### What Went Wrong?
Agreeing on the architecture and the domain model was difficult because some areas of the projects were still unclear. A subteam was working on them and did not feel comfortable making those decisions for the whole team, so there was a lot of back and forth. The subteam kept bringing questions to the team before anything was settled. 

#### What Improvements Did/Will You Make?
For the domain model and architecture diagram, the subteam working on them built the first version, then presented both in a meeting and explained them. The whole team gave feedback, and the diagrams were adjusted from that feedback. That kept the work with a small group, which was a better and more efficient use of the meeting than having everyone draft the diagrams together. 

### Individual Contributions

| Person | Contribution |
| --- | --- |
| Amal | I focused on both the technical setup and the overall organization of the WAYWO project. I set up the backend development environment. I also planned the next iteration while briefly helping with the domain model and writing the naming conventions section in the wiki. |
| Manel | For the first iteration, I worked on the domain model with Victor. |
| Victor | I worked on designing the domain model and the architecture diagram. |
| Mia | For this iteration, I worked on infrastructure and tools and the legal and ethical issues. |
| Pamela | For the first iteration I worked on risks with Lilia and on testing plan and continuous integration with Alexandre. |
| Quinton | I worked on the architecture diagram. |
| Alex | During this iteration I made the ER diagram and worked on the wiki’s “Testing Plan and Continuous Integration” with Pamela. |
| Houda | For the first iteration, I worked on the creation of personas with Lilia, which includes the student with a limited budget, the content creator, and the technology expert who is hard of hearing. |
| Lilia | For the first iteration, I worked on personas with Houda and risks with Pamela. |
| Steven | For the first iteration, I worked on setting up the frontend environment, and wrote our diversity statement. |

---

## Iteration 2

### Velocity and Contractor Estimate

**Iteration Focus:**

This iteration focused on completing the authentication and project modules, namely, Epic 1 and Epic 2.

**User Stories and Completion:**

| Story ID | Name | Planned USP | Status | AT |
| :---: | :--- | :---: | :---: | :---: | 
| [US1](https://github.com/WAYWO-capstone/WAYWO/issues/5) | As a user, I want to create an account so that I can use WAYWO. | 8 | Completed | Accepted |
| [US2](https://github.com/WAYWO-capstone/WAYWO/issues/6) | As a user, I want to log in and log out so that my account and projects are secure. | 8 |Completed |Accepted |
| [US3](https://github.com/WAYWO-capstone/WAYWO/issues/7) | As a user, I want to manage my profile so that other makers can learn more about me. | 8 |Completed |Accepted |
| [US4](https://github.com/WAYWO-capstone/WAYWO/issues/8) | As a user, I want to view another user's profile so that I can discover their projects and interests. | 5 | Completed |Accepted |
| [US5](https://github.com/WAYWO-capstone/WAYWO/issues/9) | As a guest user, I want to view projects without creating an account so that I can explore WAYWO before deciding to register. | 3 | Completed |Accepted |
| [US6](https://github.com/WAYWO-capstone/WAYWO/issues/10) | As a user, I want to follow a creator so that I can keep up with their projects and new content. | 8 | Pushed | Partially Accepted |
| [US7](https://github.com/WAYWO-capstone/WAYWO/issues/11) | As a user, I want to create an account so that I can use WAYWO. | 8 | Completed |Accepted |
| [US8](https://github.com/WAYWO-capstone/WAYWO/issues/14) | As a maker, I want to create a project with a title, description, category, and other relevant information so that I can document what I am building. | 8 | Completed |Accepted |
| [US9](https://github.com/WAYWO-capstone/WAYWO/issues/15) | As a maker, I want to edit my project information so that I can keep it accurate as my project evolves. | 5 | Completed |Accepted |
| [US10](https://github.com/WAYWO-capstone/WAYWO/issues/16) | As a maker, I want to delete my project so that I can remove projects I no longer want to share. | 3 | Completed |Accepted |
| [US11](https://github.com/WAYWO-capstone/WAYWO/issues/17) | As a maker, I want to set a project as active or completed so that others can understand its current state. | 5 | Completed | Partially Accepted |
| [US12](https://github.com/WAYWO-capstone/WAYWO/issues/18) | As a user, I want to view a project's complete history so that I can understand how it developed from beginning to end. | 8 | Pushed | Partially Accepted |
| [US13](https://github.com/WAYWO-capstone/WAYWO/issues/19) | As a maker, I want to save my project as a draft so that I can work on it before making it publicly available. | 5 | Completed | Partially Accepted |
| [US14](https://github.com/WAYWO-capstone/WAYWO/issues/20) | As a maker, I want my draft project to automatically save my changes so that I do not lose my work. | 5 | Completed | Partially Accepted |
| **Total** | | **87** | | | 

**Project Velocity after Iteration 2:**

| Metric | Value |
| :--- | :---: |
| **Completed USP** | **71 USP** |
| **Velocity** | **71 USP/Iteration** |

**Deferred Work:**

Tasks [#58](https://github.com/WAYWO-capstone/WAYWO/issues/58) and [#76](https://github.com/WAYWO-capstone/WAYWO/issues/76) were pushed which caused [US6](https://github.com/WAYWO-capstone/WAYWO/issues/10) and [US12](https://github.com/WAYWO-capstone/WAYWO/issues/18) (respectively) to be pushed to the next iteration.

**Additional Work:**

No additional tasks were added during this iteration.

**Contractor Estimation:**

| Points | Stories | Count | Hours each | Subtotal |
| :---: | :--- | :---: | :---: | :---: |
| 8 | US1, US2, US3, US7, US8 | 5 | 16 | 80 |
| 5 | US4, US9, US11, US13, US14 | 5 | 10 | 50 |
| 3 | US5, US10 | 2 | 6 | 12 |
| **Total** | | | | **142 hours** |

**Contractor Estimation** = 142 Estimated Hours * $50 CAD/hour = **$7100 CAD**

### Retrospective

#### What Went Well?
In this iteration, we delivered 12 out of the 14 user stories planned. We had a velocity of 66 instead of 71 as planned. This can be explained by the fact that we were learning to work together as a team and also seeing what would be our limit of work that could be completed. By not completing everything, we learned what is realistic of our abilities and how to work together. In addition, working separately let each team stay with its own module; no one was pulled into the other’s team tasks, so the workload stayed manageable.

#### What Went Wrong?
The two-subteam split also had a drawback: it made it hard to see the other team’s status. It was unclear when they were stuck and needed help, and unclear when they had room to take more work.

Sharing the code was also difficult. The branch setup had three levels. Someone opened a dev branch to work on a task. A PR merged that branch into a feature branch. When all tasks for that feature were completed, another PR merged that feature branch into the sprint branch. Both the feature branch and the sprint branch were protected. The issue with that is that code stayed on feature branches and was not merged into `sprint-1` often enough, so the other team could not easily build on it. For example, keeping colors and styling consistent meant a lot of back and forth through earlier PRs. The fact that the feature branches and the sprint branch were protected made that sharing even more tedious, especially while the two teams still depended on the same early code. 

We also had a few organization issues on Github. The frontend and backend labels were both pink, so they were hard to tell apart; PRs had no shared format, so they were sometimes missing important information; and issues were not moved on the project board in a consistent way (for example, an issue someone was already working on was not always in the “In Progress” column), so it was hard to keep track of the status of the work.

#### What Improvements Did/Will You Make?
These were the changes suggested at the end of the sprint:
- Give frontend and backend labels different colors
- For the branch issue, two suggestions were made. The first was to merge the completed work into the sprint branch more often, so that feature branches can be rebased onto the latest code. The second was to drop feature branches altogether and merge each dev branch directly into the protected sprint branch. We chose the second option because finished work had to pass through two protected branches, and that extra step was slowing us down while the teams still needed to share code.
- Put the PR “In Progress” when work starts and move it to “Review” when review starts, and use one PR format
  - `#TASK_NBR: TITLE` for the name
  - Using labels such as `FEAT`, `FRONT` or `BACKEND`
  - Adding a milestone `iteration-XX` to it

### Individual Contributions

| Person | Contribution |
| --- | --- |
| Amal | This sprint, I worked on the authentication feature with Manel by creating the user model and establishing the database connection. I also helped implement continuous integration testing. In addition, I helped organize the iteration by dividing tasks and establishing priorities, planned Iteration 3, and maintained the project’s organization across the GitHub Project board, Google Drive, and wiki. Finally, I developed a script to automate the creation of GitHub issues, including user stories and tasks, based on provided specifications. |
| Manel | For the second iteration, I worked on the backend side of Epic 1 (authentication) with Amal. I covered registration, login and token refresh; reading and updating a profile; following and unfollowing a creator; and uploading and deleting a profile picture. |
| Victor | This iteration I worked on in the UI design for deleting a project, and for the history/update display. I also implemented the history/update display in the front-end and had to modify and adjust some features in the backend to adequately implement the front-end. |
| Mia | This iteration, I designed the project creation form and individual project view on Figma. I implemented these pages along with the status selector in the frontend. I also created a temporary setup for the ‘Projects’ tab page to allow users to view their published and draft projects. |
| Pamela | For the second iteration, I worked on implementing backend endpoints. That is, an endpoint to update the core information of a project, one to save a project and another to autosave a project as well. I also worked on status related endpoints, such as an endpoint to publish a project (from draft to active), an endpoint to unpublish a project (from active to draft) and a general status endpoint (to change from active to complete OR complete to active). Overall, I worked on implementing these 6 endpoints along with their associated tests. |
| Quinton | I worked on restructuring the backend folders to align with our modular architecture. I then worked on creating the project and update models, along with the endpoints to create a project and fetch history of updates. Wrote unit tests to cover these additions. |
| Alex | For this iteration, I worked on the frontend for managing projects. I designed and implemented the edit project page which lets the owner of a project update the title, summary, description, category and tags. It uses the same fields as the creation form. I also implemented the UI for project deletion, which is a confirmation that requires the user to type out the exact name of the project to confirm. Moreover, I had the task to connect the status selector to the backend but it was already half working so I fixed its issues and made little improvements like closing the combo box on clicking outside and made error messages more descriptive, as well as ensuring the UI is updated properly after the update request is made to the backend. Lastly, I implemented autosave for editing project drafts which saves changes made by a user shortly after he stops typing. |
| Houda | For the second iteration, I created the project logo and the base design in Figma. I first created version 1 with Palette 1, then improved the design based on the team’s feedback and with Palette 2. I also designed the registration, login, and notification preferences pages. For frontend development, I implemented the login UI and the logout. I also added a reusable input component so our UI remains consistent. I also reviewed and approved 5 PRs. I left comments when changes were necessary. Overall, I completed 5 GitHub issues in addition to the logo and the two versions of the base design. |
| Lilia | For the 2nd iteration, I designed the public profile page and the account profile page in Figma and implemented both in the frontend. I also worked on the backend endpoints for changing email addresses and passwords and fully implement the frontend for profile editing. |
| Steven | For the second iteration, I reviewed a few designs, helped setup the CI flow, and integrated the registration on the frontend. |

---

## Iteration 3

### Velocity and Contractor Estimate

**Iteration Focus:**

This iteration focused on making progress on the documentation module, namely, Epic 3.

**User Stories and Completion:**

| Story ID | Name | Planned USP | Status | AT |
| :---: | :--- | :---: | :---: | :---: | 
| [US15](https://github.com/WAYWO-capstone/WAYWO/issues/84) | As a maker, I want to add progress updates to my project so that I can document its development over time. | 12 | In Progress | Not Reviewed |
| [US17](https://github.com/WAYWO-capstone/WAYWO/issues/134) | As a maker, I want to edit or delete my updates so that I can correct or update information. | 10 | Completed | Accepted | 
| [US6](https://github.com/WAYWO-capstone/WAYWO/issues/10) | As a user, I want to follow a creator so that I can keep up with their projects and new content. | 8 | Completed | Accepted|
| [US12](https://github.com/WAYWO-capstone/WAYWO/issues/18) | As a user, I want to view a project's complete history so that I can understand how it developed from beginning to end. | 8 | Completed | Accepted |
| **Total** | | **38** | | |

**Project Velocity after Iteration 3:**

| Metric | Value |
| :--- | :---: |
| **Completed USP** | **26 USP** |
| **Velocity** | **48 USP/Iteration** |

**Deferred Work:**

Part of US15 was pushed to next iteration due to an unforeseen reduction in team capacity following an unexpected team member departure. As the departing member was assigned to this work, additional time was required to redistribute responsibilities and adjust the team's workload.

**Additional Work:**

No additional tasks were added during this iteration.

**Contractor Estimation:**

| Points | Stories | Count | Hours each | Subtotal |
| :---: | :--- | :---: | :---: | :---: |
| 12 | US15 | 1 | 24 | 24 |
| 10 | US17 | 1 | 20 | 20 |
| 8 | US6, US12 | 2 | 16 | 32 |
| **Total** | | | | **76 hours** |

**Contractor Estimation** = 76 Estimated Hours * $50 CAD/hour = **$3800 CAD**

### Retrospective

#### What Went Well?
Most of the planned documentation work was completed. [US 15](https://github.com/WAYWO-capstone/WAYWO/issues/84) and [US 17](https://github.com/WAYWO-capstone/WAYWO/issues/134) were planned at 23 story points, and 18 of those points were finished. The remaining 5 are explained below (in section “What went wrong?”).

Pull requests were ready a day before the deadline. That left us a full day to review and merge, so the end of the sprint stayed manageable and did not feel like a rush. 

Tool decisions were made in GH discussions, which leaves a record of why a tool was chosen. The usability test tool and end-to-end testing tool were chosen after a discussion and a poll.

#### What Went Wrong?
Our teammate Alexandre Careau dropped the course. That left a gap in the team, and despite our best efforts to redistribute his workload, tasks [#127](https://github.com/WAYWO-capstone/WAYWO/issues/127) and [#128](https://github.com/WAYWO-capstone/WAYWO/issues/128) had to move to the next iteration. That is why our completed velocity was 18 against a plan of 23.

The sprint also overlapped midterms. All of us were busy with other classes, so there was less time for capstone and the remaining work was harder to finish.

Team 2 spent a lot of time reorganizing issues and user stories. The user stories had been written around a single feature without thinking about the next ones. Once the later features were added, some issues overlapped or left pieces out, so they had to be rearranged.

Task tracking was uneven. The actual completion time was not recorded consistently, so the contractor estimates were harder to calculate and the plan for the next iterations were harder to make. 

Story points and estimated hours on subtasks are still added up manually which can take up some time.

#### What Improvements Did/Will You Make?
Plan lighter sprints during midterms and finals, and put more work in sprints that do not overlap exam periods.

Record the actual completion time on each task, so that contractor estimation and future planning are based on real numbers.

Improve communication and stay consistent with it, including when a task is started, when it is finished, and when help is needed.

Look into summing story points and estimated hours from subtasks automatically, to avoid unnecessary manual calculation. 

### Individual Contributions

| Person | Contribution |
| --- | --- |
| Amal | I created a plan for iteration 4, 5, and 6. This includes user stories, E2E testing, and deployment). I cleaned up our documentation and admin structure. I also worked on research for usability testing. |
| Manel | For this iteration, I worked on research for usability testing. I also worked on acceptance testing. |
| Victor | For this iteration, I worked on refactoring and organizing the old front-end API file into multiple files organized by domain structure. I also implemented a way to synchronize the backend api’s (openAPI) to the front-end to generate Models. Added OpenApi-fetch and adapted the existing handwritten API calls to OpenApi-fetch clients. I also contributed to the UI edit update frame and added a GitHub action workflow to label PRs and a CI workflow to ensure the API model is correctly generated. |
| Mia | This iteration, I designed the form to create a new project update, error/success states for this form and the create project form, the expanded view of individual updates on the project page, and finally the update preview layout and actions to return to editing or proceed to publishing. |
| Pamela | For the third iteration, I primarily work on the backend. I implemented an endpoint to edit a project's update fields. I also implemented an endpoint to delete a project’s update. |
| Quinton | Worked on setting up the Updates API. Namely, adding an endpoint that creates an Update as well as making sure it persists in the DB. Also worked on the Iteration and Release Notes part of the documentation. |
| Alex | During this iteration, I completed the part of the wiki on missing knowledge and independent learning. I also implemented the UI for editing project updates and completed the integration of frontend with backend for it. Lastly, I designed the UI and flow for attaching media. |
| Houda | During the third iteration, I completed the economic section in our Wiki and finished and merged the UI feature that allows users to follow and unfollow a creator. I also actively participated in the usability testing discussion by creating a poll on GitHub, which led to the decision to use Maze as our usability testing tool. Additionally, I contributed to the end-to-end (E2E) testing discussion on GitHub and completed the acceptance test for viewing another user's profile. |
| Lilia | This iteration, I updated the project budget on our GitHub wiki and researched and tried several usability testing tools. I also split profile-editors.tsx into four smaller files, one for each editor, to make the code easier to read and maintain. |
| Steven | This iteration, I wrote the wiki’s performance section, reviewed minor PRs, recorded acceptance test proof for registration, and contributed to research/discussion on E2E testing and usability testing tools. |

---

## Iteration 4

### Velocity and Contractor Estimate

**Iteration Focus:**

This iteration focused on expanding project documentation and resource capabilities, allowing makers to provide more detailed insights into their projects through progress updates, problem-and-solution documentation, and file uploads. Additionally, efforts were dedicated to improving application stability and reliability by identifying and resolving existing bugs.

**User Stories and Completion:**

| Story ID | Name | Planned USP | Status | AT |
| :---: | :--- | :---: | :---: | :---: | 
| [US15](https://github.com/WAYWO-capstone/WAYWO/issues/84) | As a maker, I want to add progress updates to my project so that I can document its development over time. | 12 | Completed | Accepted |
| [US19](https://github.com/WAYWO-capstone/WAYWO/issues/143) | As a maker, I want to document problems and solutions encountered during my project so that others can learn from my experience. | 10 | Completed | Not Reviewed |
| [US20](https://github.com/WAYWO-capstone/WAYWO/issues/176) | As a user, I want to view a project's updates in chronological order so that I can follow how the project evolved. | 4 | Completed | Accepted |
| [US26](https://github.com/WAYWO-capstone/WAYWO/issues/220) | As a maker, I want to upload project files so that I can share resources needed to understand or reproduce my project. | 12 | Completed | Accepted |
| **Total** | | **38** | | |


**Project Velocity after Iteration 4:**

| Metric | Value |
| :--- | :---: |
| **Completed USP** | **38 USP** |
| **Velocity** | **45 USP/Iteration** |

**Deferred Work:**

The following bugs were deferred to next iteration.

| Bug Title |
| :--- |
| [Differentiating between draft and published (active, complete)](https://github.com/WAYWO-capstone/WAYWO/issues/258) |
| [Home Page VS Explore Page](https://github.com/WAYWO-capstone/WAYWO/issues/260) |
| **Total: 2 bugs deferred** |

**Additional Work:**

The following bugs were identified and fixed.

| Bug Title |
| :--- |
| [Categories Input in Create Project](https://github.com/WAYWO-capstone/WAYWO/issues/246) |
| [Tabs in Navigation Bar](https://github.com/WAYWO-capstone/WAYWO/issues/245) |
| ['Publish' button disappears when 'Create project' form autosaves](https://github.com/WAYWO-capstone/WAYWO/issues/247) |
| [Navigation tabs should match decided structure](https://github.com/WAYWO-capstone/WAYWO/issues/254) |
| [Cancel button should discard autosaved changes](https://github.com/WAYWO-capstone/WAYWO/issues/256) |
| **Total: 5 bugs fixed** |

**Contractor Estimation:**

| Points | Stories | Count | Hours each | Subtotal |
| :---: | :--- | :---: | :---: | :---: |
| 12 | US15, US26 | 2 | 24 | 48 |
| 10 | US19 | 1 | 20 | 20 |
| 4 | US20 | 1 | 8 | 8 |
| **Total** | | **4** | | **76 hours** |

**Contractor Estimation** = 76 Estimated Hours × $50 CAD/hour = **$3800 CAD**

### Retrospective

#### What Went Well?
All user stories planned for this sprint were completed. Only two tasks were pushed to the next sprint, and those are bugs ([#258](https://github.com/WAYWO-capstone/WAYWO/issues/258) and [#260](https://github.com/WAYWO-capstone/WAYWO/issues/260)).

Pull requests were reviewed within the day, so work did not sit waiting for a review and that kept the iteration moving. 

The PR template gave reviews a shared structure. The same sections showed up on every PR, so the important information was included and reviews stayed consistent. The CI check on titles kept them in one format (ex: #123: Title), which made the list of PRs easier to scan. 

The Nova team posted task updates in their group chat throughout the iteration, so they were up to date before the weekly meeting. 

A sheet that totals story points per task and per story was useful this iteration. It gave the lead a clearer picture of how much work was underway, and it gives the team a shared view of what is planned for this iteration and the ones after it.

#### What Went Wrong?
 After four iterations, we noticed that an epic does not always fit in one iteration. Features inside that epic still depend on features from another one, so scheduling a whole epic for a single sprint leaves some features blocked by others.

The PR title CI check only accepts one issue number. Some PRs closed two tasks, but it was not possible to list both issue numbers (or the test fails).

Stakeholder meetings that walk through acceptance tests still leave the follow-up in the minutes. Tasks, bugs and improvements created from this meeting are not opened in GH during the meeting, and the acceptance test is not linked to its task at the time, so the team has to reread the minutes afterward and make sure nothing was missed.

#### What Improvements Did/Will You Make?
Keep reviewing PRs within the day to keep the iteration moving. 

Keep the habit of posting updates in the group chat and not waiting for the weekly meeting. That shortens the meetings and ensures that we are all up to date most of the time (we don’t have to wait a whole week to get updated).

Keep the story-point sheet for planning this iteration and the ones after it to avoid overestimation or underestimation (as much as possible).

Loosen the title pattern in the PR CI check so one PR can name more than one task, and add more small checks in the same style, so that details like formatting are caught by CI to ensure consistency.

Plan the next iterations around the dependencies inside an epic. Schedule the features that others depend on first, and leave the dependent features for a later iteration. 

At the next stakeholder meeting that reviews acceptance tests, someone (other than the person taking the minutes) will create the tasks and bugs in GH during the meeting and link each acceptance test to its task. The person taking minutes can then point at those issues as the actions from the meeting.  


### Individual Contributions

| Person | Contribution |
| --- | --- |
| Amal | For this iteration, I worked on planning iteration 7, the deployment plan, as well as the end-to-end testing plan for the next couple of iterations. I organized the documentation, more specifically the discussions, the README, the wiki, and the velocity for end of iterations. I created a sheet in our shared folder that contains the plans for each aspect of the project, as well as tables for velocity calculation and sprint planning. I wrote the user consent form for the usability test and helped Lilia to proof-check the test itself. I wrote an analysis of the result as well as wrote some of the tasks that need to be created by other members (if needed). In terms of workflows, I created a template for our PRs as well as a workflow to disable/enable branch lock (it is based on iteration deadlines). I also helped in PR reviews. |
| Manel | For this iteration, I helped on PR reviews and wrote the retrospective for sprints 1 to 4. I also worked on usability testing. I made the first two tested flows on the clickable prototype on Figma: Registration and login, and View my projects. I shared the test link and worked on the analysis with the Nova subteam. I then created an “Improvement” issue type template on GH and created on GH the improvement tasks that emerged from the usability testing.|
| Victor | For this iteration I worked on adjusting the navigation feature. By restructuring the navigation bar, I was able to simplify navigation. I also added different resizing options for the navigation bar to support smaller screens and phones. After I worked on the project ressource management and all the file upload, where I worked on the UI design, I planned the upload flow (Signed URL with direct communication browser to database). I also implemented the upload logic in the frontend for the general upload component and added the project resource file upload and file display.|
| Mia |For this iteration, I worked on fixing bugs. This included removing a redundant ‘Save changes’ button on the edit project page and replacing it with a ‘Publish’ button, changing the functionality of the ‘Cancel’ button on both the edit and create project forms so it discards autosaved changes and shows the user a confirmation dialog before doing so, removing the automatic redirect to the edit draft page after autosave begins, and finally making the buttons on the profile page responsive by opening placeholder sections for features that are not implemented yet. |
| Pamela | For this iteration, I worked on the initial implementation of a backend endpoint that allows project updates to be linked to each other. Afterwards, I worked on 3 other endpoints. First, an endpoint that lists the following the user currently logged in. Then, an endpoint that lists the following of any other public creator. And finally, modifying the user endpoint to return the follower count and following count along with its public information. Furthermore, I worked on some frontend pages. First, I added a public following page that displays the list of following of a specific user. Second, I added a section in the profile page to display the followings of the currently logged in user, with responsive cards. Thirdly, I added the fields in the public user profile to display the follower count and following count. Finally, I worked on the integration. Ensuring these frontend pages effectively use the newly created social/following related endpoints.|
| Quinton |Fixed a bug regarding missing category options when creating a project. The solution included seeding in pre-defined category options and changing the style/refactoring the UI for the category dropdown. Then I re-worked the problem/solution API to have bidirectionality and enforce type rules. I closed off this user story by building the UI for it, including adding an input for the feature in the create/edit update forms, and adding the corresponding labels for each update in the project view. Helped out on reviewing PRs. Worked on the Iteration and Release Notes wiki, specifically the Velocity and Contractor Estimates section for each iteration in release 1.|
| Alex | For this iteration, I built the UI for adding progress updates to a project and connected it to the backend. The create and edit forms for updates now share one layout, an update type picker and the same validation, and I added tests for creating updates. I then implemented the backend for project file uploads, covering both the upload API and storing and validating files. Files go directly from the browser to Cloudflare R2 through temporary signed links. After a review comment, I made each upload link single-use, so a verified file can’t be replaced. I also wrote the database migration and tests for the upload and project resources endpoints. After that, I connected the file upload UI to this API, so uploaded files are attached to the correct project and listed in its resources for anyone viewing it. I also fixed a bug where a placeholder was shown on profiles without a bio. Finally, I reviewed multiple PRs.|
| Houda |For this iteration, I worked on setting up Playwright for E2E testing. I configured Playwright in the frontend, added the scripts needed to run the tests, and created two starter test files for the home page and login. I also wrote a setup guide in the README so the rest of the team can easily run the tests. All 4 tests passed, and I merged the work in PR #266. I also documented my learning of Playwright in issue #293 (LLL), including the resources I used and what I implemented. I also worked on the Figma prototype for usability testing. I was responsible for making the Create a Project and Create an Update for a Project flows clickable. Once I finished both flows, I shared the Figma links and a screen recording with the team so they could be used for the Maze usability test. Shared the Maze link with my family and friends. With the Nova team, I worked on the analysis of the usability testing results. |
| Lilia | I refactored the account settings frontend by splitting the profile-editors file into smaller components. I created Figma flows for editing the bio, email, password, and profile photo. I also fixed prototype flows that started on the wrong screen or had buttons that didn’t respond and I set up the usability study in Maze and verified the flows before sharing it.|
| Steven | I worked on the figma prototypes for two usability test flows: editing an update, and viewing my public profile. I implemented the filtering (by type) and sorting (by upload date) for project updates. I worked on a few improvements/bugs including the one for relative time stamping, and the login page rebranding. Reviewed two PRs, and recorded the middle third of the release demo video.|

---

# Release 2
## Overall Summary 
TBD

## Iteration 5

### Velocity and Contractor Estimate

**Iteration Focus:**

This iteration focused on files and media in the documenting epic: attaching media to updates, previewing a project before publishing, and editing or deleting uploaded media.

**User Stories and Completion:**

| Story ID | Name | Planned USP | Status | AT |
|---|---|---|---|---|
| [US 16](https://github.com/WAYWO-capstone/WAYWO/issues/129) | As a maker, I want to attach images and other media to an update so that I can visually document my progress. | 8 | Completed | Accepted |
| [US 21](https://github.com/WAYWO-capstone/WAYWO/issues/180) | As a maker, I want to preview my project before publishing it so that I can verify that its information and resources are presented correctly. | 8 | Completed | Accepted |
| [US 43](https://github.com/WAYWO-capstone/WAYWO/issues/351) | As a maker, I want to replace or delete media I have attached to an update so that my visual documentation stays accurate and I can remove images I no longer want to share. | 8 | Completed | Accepted |
| **Total** | | **24** | | |

**Project Velocity after Iteration 5:**

| Metric | Value |
|---|---|
| Completed USP | 24 USP |
| Velocity | 24 USP/iteration |

**Deferred Work:**

No tasks or user stories were pushed to the next iteration.

**Additional Work:**

- US 43 was added to the iteration on Nov 25 (after the iteration started). It combines the created US 43 and US 44, because replacing media means deleting the old file and uploading a new one, so US 44 is retired. Work on it started after the US 16 upload API was merged.
- A non-urgent bug that was planned for the next iteration was fixed.

**Contractor Estimation:**

| Points | Stories | Count | Hours each | Subtotal |
|---|---|---|---|---|
| 8 | US 16, US 21, US 43 | 3 | 16 | 48 |
| **Total** | | | | **48 hours** |
 
Contractor Estimation = 48 Estimated Hours * $50 CAD/hour = **$2400 CAD**

### Retrospective

#### What Went Well?
The team was on track to finish all planned work by the night before the deadline. PRs were reviewed quickly, which kept work moving. Even a non-urgent bug planned for the next iteration was fixed early.

#### What Went Wrong?
Tasks were split too late for one of the subteams, so most of the work happened in the second week. Follow-up work found in PR reviews (like PR #342) wasn't always recorded as a new task right away. It also wasn't clear which acceptance tests and tasks were still missing for a story.

#### What Improvements Did/Will You Make?
We will split stories into tasks at the start of the iteration and spread the work across both weeks. When a PR review finds new work, we will create the task right away and link it to the PR. We will also assign one spokesperson for each user story and its acceptance test. They keep the team lead informed, make sure the acceptance criteria are met with proof, and join the related PRs. In addition, to ensure a better flow, the team lead will list which user stories must be finished before each stakeholder meeting.

### Individual Contributions

| Person | Contribution |
|---|---|
| Amal | I did all tasks related to deployment. I updated the documentation in the wiki on testing and deployment to match what we are actually planning and already have implemented. I also completed my tasks related to end-to-end testing. I did the backend of allowing projects to be archived. I did the plan for the next iteration and created some workflows based on the feedback from iteration 4. I also reviewed PRs. |
| Mia | This iteration, I implemented the frontend for archiving projects and displaying media in project updates, allowing users to view image and video attachments directly in the update timeline and access files. I also added backend support for generating short-lived signed URLs for displaying update attachments. Additionally, I reviewed PRs and acted as the spokesperson for US 16, ensuring all acceptance criteria were met, adding proof to the US and AT, and keeping track of and reporting progress. |
| Quinton | Implemented media upload and delete APIs for updates. Reviewed PRs. |
| Alex | This iteration, I implemented a part of the backend for processing update images in the background when a user uploads image media for updates. This takes care of removing metadata such as location information, and also converts the images to WebP before storing them in our R2 object storage buckets. Moreover, I implemented an improvement where a user can enable editing for an update title and body by clicking on the fields themselves. The same was implemented for the biography and email in the user profile. |
| Pamela | For this iteration, I fully built the external links feature across the backend and frontend. On the backend, I added two new endpoints: one to retrieve the saved links for a project, and another that lets only a project owner add a link to their own project. With those, I added a database migration so those links are saved with the project. On the frontend, I connected the project's "Resources" section to both newly created endpoints. Users can open saved links directly from the project page; clicking one brings them to the link's web page. Project owners can also save a new link using the "Add link" form. I also made some updates to the UI of the "Files" section so project owners click "Add file" to reveal the upload area. Both actions have a "Cancel" button that closes the form or upload area. Finally, I updated the "Resources" header to show a single total resources count for both uploaded files and saved links.<br><br>In addition, I updated the landing page route so that when a guest visits the site's root URL, they're redirected to the Explore page, and signed-in users are redirected to the Home page. I also pointed the logo to the same route so clicking it follows the same behaviour, and added checks for both session states.<br><br>Finally, I added visibility explanations to the Drafts tab in the My Projects page and in the publish step, allowing the project owner to understand who can view their drafts and what changes when they publish. |
| Lilia | This iteration, I built the project preview page, added the Preview button to the Create Project form, and wrote frontend tests. I also manually verified that the preview shows the latest edits, that users can return to editing with their changes intact, and that the project stays unpublished. |
| Manel | This iteration, I wrote the end-to-end tests for logging in once and reusing that session, creating a project and saving it as a draft, autosaving, publishing, adding progress updates, and editing and deleting an update. I also reviewed teammates' PRs.<br><br>I was also the spokesperson for US 21, meaning that I was responsible for making sure that every acceptance criterion is met, that the proof is in the comments on both the US and its AT, and for telling the team lead about any concerns about how the US is progressing. |
| Houda | This iteration, I set up the infrastructure for our end-to-end tests, building on what I learned in my LLL spike on Playwright test automation. I made the tests read the base URL from an environment variable, and I added a test database reset and seed so every run starts from the same clean data. I wrote reusable fixtures for users and projects, and I wrote E2E tests for signing up, logging in, and logging out. Finally, I added a link to the E2E README. |
| Victor | |
| Steven | This iteration, I worked on two bugs (discarding changes popup with no changes made; missing password validation on registration), one improvement (reworking the avatar dropdown menu), and the banner image upload for projects.<br><br>Reviewed 4 PRs, including one authored by Victor, who helped me polish and fix my banner image upload PR. |

---