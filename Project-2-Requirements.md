# Project 2 - Angular single-page application
# Arlington .NET / Mark Moore
## Begin: January 14, 2021 
## DUE: February 2, 2021

***

This project will have an Angular Front-End with a RESTful API Back-End, both of your teams creation. It will also make use of a 3rd-Party API to offer some specific additional functionality. 
Your team will brainstorm a unique idea for a website that offers specific functionality and use the 3rd-Party API to enhance that website. Ideally, 80% of the functionality will be coded by you while <20% is implemented through the 3rd-Party API.
You will need to create a project proposal and submit it to your trainer for approval. 

***
## ASP.NET Core REST service
* Have exception handling on requests to APIs
* Deploy to Azure App Service.
* Follow standard HTTP uniform interface.
* Create an architecture with separation of concerns between domain/business logic, data access, and API endpoints.
* Use the Repository Pattern. Maintain data access in a separate Library Project within the same .sln.
* Have server-side validation.
* Support filtering or pagination.
* Utilize logging for exceptions and out-of-range values.
* Must make use of an external API.
* (+5) Implement authentication and authorization with Auth0 or Okta.
* (+5) Implement hypermedia or an API Description Language, e.g. using Swashbuckle.
* (+5) Implement custom filters or exception handlers, e.g. exception-handling.

## Entity Framework Core
* Use a Code or Model-First approach.
* Leverage a DB to manage application state. This can be an Azure Db, PostgreSql, or other.
* All DB/network access should be async.

## Azure Pipelines
* Use Azure Pipelines to implement CI/CD.
* Builds the application on PR-to-Main Trigger.
* Runs all unit tests.
* * SonarCloud
* * * Code coverage must be at least 60% for API, at least 50% for Angular app.
* * * Reliability/Security/Maintainability must be scored at least a B.
* * * (+5) Code Coverage on API >80% 
* * * (+5) Code Coverage on Angular App >70% 

## Agile/Scrum processes
* * Use a Kanban board to track user stories across team.
* * Have Daily Team Standup meetings.

## Design proposal Requirements (in order):
* Include names of all members of the team. Choose a team leader and note this here.
* Create a detailed sales description for the project.
* Describe a Minimum Viable Product (MVP).
* Describe the 3rd-party API that you want to use.
* Create minimum 5 user stories.
* Include at least 3 stretch goals.
* Create a User Interaction Model.
* Include a link to your Kanban Board (or equivalent).
* Include a link to the repo containing your application in the Batch Org.
* The database model must be at least as complicated as p1. (e.g. how many tables, relationship complexity) 
* This project must be at least as complex as project 1.
* Name your repo by the convention 'P2GroupName'.
* Email your proposal to mark.moore@revature.com.
* Include your project proposal doc at the root of your p2 repo.