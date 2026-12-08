Our deployment target for WAYWO is an alpha release for the stakeholder’s trusted clients. This release will allow users to test the application and provide feedback before further development. 

## Release strategy
The release will follow three stages:
Stakeholder sign-offs: Demonstrate progress and obtain stakeholder feedback at agreed milestones.
Family and friends: Allow a small group to try the application and provide feedback
Alpha release: Release WAYWO to the stakeholder’s trusted clients for testing and feedback.
Each stage will help identify issues and improvements before expanding access. Feedback and significant bugs will be documented and prioritized for future development. The team will verify that the application’s main features work as expected before proceeding to the next stage. 

## Deployment record
The deployment record will include the release date, version, deployed changes, known issues, and relevant stakeholder feedback. After the alpha release, the team will document recommended improvements and future deployment steps to support the stakeholder in continuing the project. 

| Version | Date | Environment | Changes | Notes |
| ------- | ---- | ----------- | ------- | ----- |
|         |      |             |         |       |

Version: Identifies the release.
Date: When it was deployed.
Environment: Where it was deployed (e.g., development, staging, or alpha).
Changes: What features or fixes are included.
Status / Notes: Whether deployment succeeded and any known issues.

## Deployment diagram
<img width="262" height="599" alt="image" src="https://github.com/user-attachments/assets/18c89b05-eb6b-440d-b2b0-96cb76ca6624" />

## Infrastructure
WAYWO will use a client-server architecture with a separate frontend, backend, and database.
* Frontend: React and TypeScript provide the user interface, accessed through a web browser.
* Backend: Python and FastAPI handle application logic and API requests.
* Database: PostgreSQL stores application data, including projects and their associated information.
* Hosting: We compared free-tier options for each part of the system (full comparison: [[Hosting Choice and Free-Tier Limits]]). The frontend is on Cloudfare Pages, the FastAPI backend on Render's free web service, the PostgreSQL database on Neon, and uploaded media and project files in Cloudflare R2. The backend sleeps after that can take up to about a minute. 
* Security: HTTPS will protect data transmitted between the browser and backend. Database credentials, JWT signing keys and Cloudflare R2 credentials will be stored securely using the hosting provider's environment variables or secret management, rather than being committed to the repository. Access to the alpha release will be limited to the intended testers where practical, with private projects and user-specific operations protected by server-side authentication and authorization checks. User passwords will be securely hashed using Argon2 and never stored in plain text.

## Manual testing before deployment
Before deploying to production (i.e., prior to an iteration’s changes being finalized, merged to main, and deployed to production), a manual regression test must be done on our staging environment. See [Regression testing](https://github.com/WAYWO-capstone/WAYWO/wiki/Testing-Plan-and-Continuous-Integration#regression-testing) for the list of features/flows that must be checked for.
