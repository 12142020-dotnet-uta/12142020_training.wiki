# Project 2 - Angular single-page application
# Arlington .NET / Mark Moore
## Begin: January 14, 2021 
## DUE: February 2, 2021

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

## Design proposal Requirements:
* Include all members of the team.
* Create a sales description for the project.
* Include a link to your Kanban Board (or equivalent).
* Include a link to the repo containing your application in the Batch Org.
* Name your repo by the convention 'P2Group1'
* Create minimum 5 user stories.
* Choose a team leader. Include this in the Proposal.
* Describe a Minimum Viable Product (MVP).
* Include at least 3 stretch goals.
* The database model must be at least as complicated as p1. (e.g. how many tables, relationship complexity) 
* Create a User Interaction Model.
* This project must be at least as complex as project 1.