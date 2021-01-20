# Project 2 - Angular single-page application
# Arlington .NET / Mark Moore
## Begin: January 14, 2021 
## DUE: February 2, 2021

***

You and your team will brainstorm a unique idea for a website that offers specific functionality and use a 3rd-Party API to enhance that website. Ideally, 80% of the functionality will be coded by you while <20% is implemented through a 3rd-Party API.
This project will have an Angular Front-End with a RESTful API Back-End. Your team will create both of these from scratch in either Visual Studio or Visual Studio Code. This project will also make use of a 3rd-Party API to offer some specific additional functionality. 
You will implement a CI/CD pipeline to build, test, and deploy your application using an Azure DevOps Pipeline. You will run Static Code Analysis directly from you pipeline using SonarCloud.io.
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
* (up to +5) Implement authentication and authorization with Auth0 or Okta. You may use the built in Identity Authorization template with VS for partial credit. 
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
  * SonarCloud
  * Code coverage must be at least 60% for API, at least 50% for Angular app.
    * Reliability/Security/Maintainability must be scored at least a B.
    * (+5) Code Coverage on API >80% 
    * (+5) Code Coverage on Angular App >70% 

## Agile/Scrum processes
* Use a Kanban board to track user stories across team.
* Have Daily Team Standup meetings.

## Design proposal Requirements (in order):
* Include names of all members of the team. Choose a team leader and note this here.
* Create a detailed sales description for the project.
* Describe a Minimum Viable Product (MVP).
* List and describe the 3rd-party API that you want to use.
* List a minimum of 5 user stories.
* List at least 3 stretch goals.
* Create and display a User Interaction Model along with a link if you've designed it elsewhere.
* Include a link to your Kanban Board (or equivalent).
* Include a link to the repo containing your application in the Batch Org.

## Additional Requirements:
* The database model must be at least as complicated as p1. (e.g. Number of tables, Entity-Relationship complexity) 
* This projects functionality must be at least as complex as Project 1.
* The production version of your application must be in the Batch GitHub Organization.
* Your CI/CD pipeline must be triggered by the Batch organization repo.
* Name your repo by the convention 'P2_GroupName'. (eg. P2_AirlineRatingsGroup)
* Email your proposal as a .doc or .docx to mark.moore@revature.com. Name the document the same as your Group Name. (eg. AirlineRatingsGroup)
* Include your project proposal doc at the root of your p2 repo.