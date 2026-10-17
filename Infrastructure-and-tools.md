The following technologies were chosen based on team discussions, research into different options, and polls conducted among the team in GitHub. We also considered the technologies that team members already have experience with since using familiar tools can make development easier and reduce the learning curve.

## Frontend: TypeScript and React
* React was chosen because it is widely used for building interactive and reusable user interfaces. Its component-based structure will allow us to organize the application into smaller, reusable components
* TypeScript was chosen instead of plain JavaScript because it adds static typing, which can help catch errors during development and make the code easier to maintain as the project grows
* The team already has experience with both React and TypeScript from previous school projects, which reduces the learning curve and allows us to focus more on implementing the project's features


## Backend: Python and FastAPI

The team considered Django, Flask, and FastAPI as possible backend frameworks. We compared the three options and created a poll on GitHub to gather the team's preference. FastAPI was ultimately selected.

[Python Framework Poll](https://github.com/WAYWO-capstone/WAYWO/discussions/3)

* FastAPI allows us to build REST APIs using Python and provides automatic API documentation. It is relatively lightweight compared to Django while still providing the functionality needed for our backend
* Python is widely used and has a large number of libraries and resources available, making it easier for the team to find support and solutions when needed

### Server: Uvicorn

We chose Uvicorn to run our FastAPI backend
* Uvicorn is an ASGI server that allows our FastAPI application to run and handle requests
* It is lightweight and works well with FastAPI
* It can be used during development to run and test our backend locally

## Machine Learning: Scikit-learn
* Scikit-learn provides implementations of common machine learning algorithms and tools for tasks such as data preprocessing, model training, and evaluation
* It works well with Python and integrates easily with the other libraries we plan to use
* It is also well documented and provides the functionality needed for the machine learning features planned for the project

## Database
The team discussed whether a SQL or NoSQL database would be a better fit for the project. A poll was created on GitHub to gather the team's preference, and the team decided to use a SQL database.

[Database Poll](https://github.com/WAYWO-capstone/WAYWO/discussions/1)

### PostgreSQL
We chose PostgreSQL as the database for our application
* PostgreSQL is a relational database, which is a good fit for our application because it will have relationships between different types of data
* It provides features such as constraints and transactions that help maintain data consistency
* PostgreSQL is also widely used and can support the project as it grows

### SQLAlchemy
We chose SQLAlchemy to handle the interaction between our Python backend and PostgreSQL database
* SQLAlchemy allows us to work with the database using Python instead of writing SQL queries for every operation
* It makes it easier to define and manage relationships between different database tables
* SQLAlchemy works well with both Python and PostgreSQL, making it a good fit for our technology stack

### Alembic
We chose Alembic to manage changes to our database structure
* Alembic allows us to create and manage database migrations, such as adding a new table or changing an existing column
* This makes it easier to keep the database structure up to date as the project changes
* Alembic works well with SQLAlchemy and PostgreSQL, which are already part of our technology stack

## Testing
### Pytest
* Pytest provides a simple way to write and run automated tests in Python
* It supports features such as fixtures that can help us test individual components of the backend
* Automated testing will allow us to detect regressions and verify that new changes do not break existing functionality
* Pytest will also be used to verify that generated documentation links to valid content from the correct project.

### Vitest with React testing library
* Vitest was chosen because it integrates well with our React and TypeScript frontend and provides a fast testing environment.
* React Testing Library allows us to test components based on how users interact with them, such as filling out forms and submitting comments.
* TypeScript type checking and Playwright end-to-end tests will help catch type errors and verify critical user flows.

## Continuous Integration: GitHub Actions
* GitHub Actions was chosen because it integrates with GitHub and can automatically run checks when changes are submitted.
* The backend pipeline will run Ruff checks, database migrations, and Pytest, while the frontend pipeline will run ESLint, TypeScript type checking, Vitest, and a production build.
* Automating these checks will help catch errors early and ensure changes are tested before being merged.













