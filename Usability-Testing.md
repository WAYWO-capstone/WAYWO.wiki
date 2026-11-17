# Round One - Nov 14

## Overview

Every participant could finish the main flows, but five tasks had misclick rates above 50%. They fall into four areas: **registration**, **viewing your projects**, **editing profile fields** (email and bio) and **viewing your public profile**. The problem is finding where to click, not finishing the task.

| | |
|---|---|
| **Test** | WAYWO User Flow Test on Maze, a click-only Figma prototype, about 10 minutes long |
| **Participants** | 26 agreed to the consent form. 20 started the first task, and 18 to 19 completed each later block |
| **Blocks** | 10 prototype tasks, 3 multiple-choice questions, 1 rating scale and 2 open questions |
| **Success** | 100% on 9 of 10 tasks. *Update your email* reached 94.4%, because one person dropped off |
| **Ease of updating a project** | Rated 4.3 out of 5 on average |
| **Source** | [Maze report](https://app.maze.co/report/WAYWO-User-Flow-Test/1Z8h9qf6mJKoFQHVlcMsqvAsvIHmQwAI/intro) |

## Analysis

For most participants, the hard part was where to click, not whether they could finish. The five tasks with misclick rates above 50% trace back to four design causes.

<img width="860" height="507" alt="image" src="https://github.com/user-attachments/assets/eee1b6c9-641c-429c-915b-1735a84eb4c7" />


> **Note:** All 10 tasks had 94% to 100% success, so success rate does not separate them. Misclick rate is the measure to compare.

### Task findings

#### View my projects (71.1% misclicks, 28.6 s)
People clicked the project tiles on the home page, but those tiles weren't linked in the prototype. Two participants said this unprompted: one first tried the home page tiles and its link, and only got there through the navigation header. Paths also show detours through the Drafts tab before people reached the published project.

#### Update your email (69.6% misclicks, 1 drop-off)
People clicked the email value itself instead of the pencil icon. One participant reported that clicking the email opened a new email to "Anna" instead of an edit field. That points to the email showing as a `mailto:` link in Figma. This was the only task with a drop-off, and one participant named it as the hardest task.

#### Registration (65.0% misclicks, 41.4 s, the slowest form task)
The test starts on the login screen. Many participants clicked the login fields or filled in the login form before finding the sign-up link. A few went back to the login screen or the home page dropdown after creating an account.

#### Update your bio (56.9% misclicks)
The same pattern as email. Several paths open *Password – Edit* before *Bio – Edit*, so the edit icons are easy to mix up. One participant said they had to learn to click the pencils, not the field.

#### View my public profile (51.7% misclicks, 175.6 s average)
The path is **Home → profile dropdown → Public profile**. Several people opened the dropdown twice before finding it. The 175.6 s average is far above every other task and is probably skewed by one or two people leaving the tab idle.

#### Lower-friction tasks
Add a project update (33.7%), update your password (33.3%), create a project (29.3%), log in (22.4%) and change your profile photo (20.0%). These need no redesign.

### Survey questions

**Draft visibility (19 answers)**
- Only they can see a draft: 63% (12)
- Shared with people they choose: 37% (7)
- Public: 0%

So a third of participants misunderstand what a draft is, and one open answer asks for exactly this label.

**Where they first looked to edit an update (19)**
- The update's title or text: 47% (9)
- The Edit project button: 21% (4)
- The three-dot menu: 16% (3)
- Don't remember: 16% (3)

Only 3 in 19 went straight to the three-dot menu that holds the edit option.

**Date format (19)**
- Relative time ("4 days ago"): 53% (10)
- Exact date: 37% (7)
- No preference: 11% (2)

One participant suggested a mix: relative for recent updates and an exact date for older ones.

**Ease of finding where to update a project (19)**
Average 4.3 out of 5.

| Rating | Share |
|---|---|
| 5 | 58% |
| 4 | 21% |
| 3 | 16% |
| 2 | 5% |
| 1 | 0% |

### Open feedback

Out of the 18 answers to *"What was the hardest task"* and the 17 answers to *"What is one thing you would change"*, most were N/A. The rest raised the same few themes:

- Home page project tiles should be clickable (3 participants)
- Profile fields: clicking the field should edit it, not just the pencil icon (3)
- Label drafts as visible only to you and published projects as public (1)
- Use relative dates for recent updates and exact dates for older ones (1)
- **Positive:** four participants called the app smooth, intuitive or similar to other social platforms

### Limits of this data

- With 18 to 20 people per task, one person moves a percentage by about 5 points.
- In a click-only prototype, every click outside a hotspot counts as a misclick, so it is important to read misclick rates by comparing tasks with each other, not as absolute scores.
- Six of the 26 people who consented never started the first task.
- The *Change your profile photo* task had no instruction text in Maze, only the typing reminder.

## Action items and tasks

| Issue | GitHub issue | Story |
|---|---|---|
| Make timestamp relative instead of absolute when viewing update history | [#178](https://github.com/WAYWO-capstone/WAYWO/issues/178) | [US 20](https://github.com/WAYWO-capstone/WAYWO/issues/176) |
| Label draft visibility on the Drafts tab and the publish step | [#321](https://github.com/WAYWO-capstone/WAYWO/issues/321) | [US 13](https://github.com/WAYWO-capstone/WAYWO/issues/19) |
| Make an update's title and text open edit mode, and show a visible edit icon to the owner | [#322](https://github.com/WAYWO-capstone/WAYWO/issues/322) | [US 17](https://github.com/WAYWO-capstone/WAYWO/issues/134) |
| Make profile fields open edit mode on click | [#323](https://github.com/WAYWO-capstone/WAYWO/issues/323) | [US 3](https://github.com/WAYWO-capstone/WAYWO/issues/7) |
| Rework the avatar menu | [#325](https://github.com/WAYWO-capstone/WAYWO/issues/325) | [US 3](https://github.com/WAYWO-capstone/WAYWO/issues/7) |
