# Contractor Estimation - Assumptions

> **Contractor Estimation Methodology:** Contractor estimates are calculated by multiplying the total estimated development hours for an iteration by a fixed hourly contractor rate of **$50 CAD/hour**. Since actual hours worked are not tracked, calculations are based on the ideal hours estimated for each task. This rate is used consistently across all iterations and releases to ensure comparable estimates. The selected rate is a hypothetical benchmark informed by software development contractor rates in Montreal. These figures represent estimated contractor costs rather than actual expenses, as this is an unpaid university project.

**Estimated Contractor Cost = Total Estimated Hours × $50 CAD/hour**

---

# Release 1
## Overall Summary 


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

#### What Went Wrong?

#### What Improvements Did/Will You Make?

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

| Story ID | Name | Planned USP | Status |
| :---: | :--- | :---: | :---: |
| [US1](https://github.com/WAYWO-capstone/WAYWO/issues/5) | As a user, I want to create an account so that I can use WAYWO. | 8 | Completed |
| [US2](https://github.com/WAYWO-capstone/WAYWO/issues/6) | As a user, I want to log in and log out so that my account and projects are secure. | 8 | Completed |
| [US3](https://github.com/WAYWO-capstone/WAYWO/issues/7) | As a user, I want to manage my profile so that other makers can learn more about me. | 8 | Completed |
| [US4](https://github.com/WAYWO-capstone/WAYWO/issues/8) | As a user, I want to view another user's profile so that I can discover their projects and interests. | 5 | Completed |
| [US5](https://github.com/WAYWO-capstone/WAYWO/issues/9) | As a guest user, I want to view projects without creating an account so that I can explore WAYWO before deciding to register. | 3 | Completed |
| [US6](https://github.com/WAYWO-capstone/WAYWO/issues/10) | As a user, I want to follow a creator so that I can keep up with their projects and new content. | 8 | Pushed |
| [US7](https://github.com/WAYWO-capstone/WAYWO/issues/11) | As a user, I want to create an account so that I can use WAYWO. | 8 | Completed |
| [US8](https://github.com/WAYWO-capstone/WAYWO/issues/14) | As a maker, I want to create a project with a title, description, category, and other relevant information so that I can document what I am building. | 8 | Completed |
| [US9](https://github.com/WAYWO-capstone/WAYWO/issues/15) | As a maker, I want to edit my project information so that I can keep it accurate as my project evolves. | 5 | Completed |
| [US10](https://github.com/WAYWO-capstone/WAYWO/issues/16) | As a maker, I want to delete my project so that I can remove projects I no longer want to share. | 3 | Completed |
| [US11](https://github.com/WAYWO-capstone/WAYWO/issues/17) | As a maker, I want to set a project as active or completed so that others can understand its current state. | 5 | Completed |
| [US12](https://github.com/WAYWO-capstone/WAYWO/issues/18) | As a user, I want to view a project's complete history so that I can understand how it developed from beginning to end. | 8 | Pushed |
| [US13](https://github.com/WAYWO-capstone/WAYWO/issues/19) | As a maker, I want to save my project as a draft so that I can work on it before making it publicly available. | 5 | Completed |
| [US14](https://github.com/WAYWO-capstone/WAYWO/issues/20) | As a maker, I want my draft project to automatically save my changes so that I do not lose my work. | 5 | Completed |
| **Total** | | **87** | |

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

#### What Went Wrong?

#### What Improvements Did/Will You Make?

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

| Story ID | Name | Planned USP | Status |
| :---: | :--- | :---: | :---: |
| [US15](https://github.com/WAYWO-capstone/WAYWO/issues/84) | As a maker, I want to add progress updates to my project so that I can document its development over time. | 12 | In Progress |
| [US17](https://github.com/WAYWO-capstone/WAYWO/issues/134) | As a maker, I want to edit or delete my updates so that I can correct or update information. | 10 | Completed |
| [US6](https://github.com/WAYWO-capstone/WAYWO/issues/10) | As a user, I want to follow a creator so that I can keep up with their projects and new content. | 8 | Completed |
| [US12](https://github.com/WAYWO-capstone/WAYWO/issues/18) | As a user, I want to view a project's complete history so that I can understand how it developed from beginning to end. | 8 | Completed |
| **Total** | | **38** | |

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

#### What Went Wrong?

#### What Improvements Did/Will You Make?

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

| Story ID | Name | Planned USP | Status |
| :---: | :--- | :---: | :---: |
| [US15](https://github.com/WAYWO-capstone/WAYWO/issues/84) | As a maker, I want to add progress updates to my project so that I can document its development over time. | 12 | In Progress |
| [US19](https://github.com/WAYWO-capstone/WAYWO/issues/143) | As a maker, I want to document problems and solutions encountered during my project so that others can learn from my experience. | 10 | In Progress |
| [US20](https://github.com/WAYWO-capstone/WAYWO/issues/176) | As a user, I want to view a project's updates in chronological order so that I can follow how the project evolved. | 4 | In Progress |
| [US26](https://github.com/WAYWO-capstone/WAYWO/issues/220) | As a maker, I want to upload project files so that I can share resources needed to understand or reproduce my project. | 12 | In Progress |
| **Total** | | **38** | |


**Project Velocity after Iteration 4:**

| Metric | Value |
| :--- | :---: |
| **Completed USP** | **[] USP** |
| **Velocity** | **[] USP/Iteration** |

**Deferred Work:**

**Additional Work:**

The following bugs were identified and fixed.

| Bug Title |
| :--- |
| [Categories Input in Create Project](https://github.com/WAYWO-capstone/WAYWO/issues/246) |
| [Tabs in Navigation Bar](https://github.com/WAYWO-capstone/WAYWO/issues/245) |
| ['Publish' button disappears when 'Create project' form autosaves](https://github.com/WAYWO-capstone/WAYWO/issues/247) |
| [Navigation tabs should match decided structure](https://github.com/WAYWO-capstone/WAYWO/issues/254) |
| [Cancel button should discard autosaved changes](https://github.com/WAYWO-capstone/WAYWO/issues/256) |
| **Total: [] bugs fixed** |

**Contractor Estimation:**

### Retrospective

#### What Went Well?

#### What Went Wrong?

#### What Improvements Did/Will You Make?

### Individual Contributions

| Person | Contribution |
| --- | --- |
| Amal | |
| Manel | |
| Victor | |
| Mia | |
| Pamela | |
| Quinton | |
| Alex | |
| Houda | |
| Lilia | |
| Steven | |