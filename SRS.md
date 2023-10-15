# Introduction
## Purpose
This project is a continuation of the development of a bank account management system that has been lacking several implementations. New features will be developed and the web application will be deployed into a UAT to allow testing before releasing to production. 

## New features and capabilities
* Adding a home page when entering the `root url`.
* Allow users to add a new field into the Bank Accounts data, `country`, when creating a new account. 
* Write Unit Tests and Functional Tests for the backend API code.
* Set Git-hub flow as the branch-based workflow strategy.
* Use Azure Application Insights to enable monitoring of the application.
* Deploy the User Acceptance Testing (UAT) environment to mimic the production environment and will be used to test the application before releasing it.

## Audience
This is a university project simulating a banking system. It was developed with the professor as a guide and the class acted as a collaborating team. 

# Constraints
* Using a free Azure subscription: deployments were deleted every day in the Azure portal.
* Using the same resource group limited students to choose a region (for hosting location) not chosen by others. Although there were enough regions for everyone, it showed to be an `error` when deploying to Azure.
* Adaptation and understanding to the given coding schema. 
* Installing and updating all the required dependencies. 

# General System Description
## System
The Banking System software requires the implementation of:
* Frontend: what users see and interact with
* Backend: logic behind frontend, including required databases
* Infrastructure: deploying in Azure

It will have 3 main deploying environments:
* Development: for Azure
* Local: on computer (locally)
* UAT: for user acceptance testing

## System architecture design

### Frontend
The frontend will have a `.yml` file for deploying both development and UAT environments. Additionally, it will contain `launch.json` and `tasks.json` for local deployment. It will also have source code mainly written in Vue.js where all the web app's visuals will be applied. The `index.js` will specify the possible routes, connecting them to their corresponding componenets. The `.env` of three environments will be present in this section specifying: `NODE_ENV`, `VUE_APP_ROUTE_URL`, and `VUE_APP_ENV_VAR_FILLE_NAME`. 

The new features developed for the frontend include a home page when entering the root url and creating a new field in the Accounts section, country, for user to enter the country of their bank account. 

### Backend
The backend will have a `.yml` file for deploying both development and UAT environments. Additionally, it will contain `launch.json` for local deployment. It contains the code and logic for backend api written mostly in Python. The `init` file in this section will be crucial to determining the type of deploying environment as well as creating the database for the bank accounts. The `function tests` and `unit tests` will be specified and implemented along with the configuration for the environments (such as defining variables for debugging).

### Infrastructure
The infrastructure will be used for the Azure deployment. The `.yml` file will be used for development and UAT specifications. All the parameters for both environments will be defined along with the location for the Azure hosting. 

As an Azure addition, Application Insights and Azure Monitor will be added. They will be defined in the parameters for both `dev` and `uat` and their functionality will be defined throughout main.bicep. After successful deployment, these features will be visible in the Azure Portal and monitoring as well as application insights will be available for the banking web app. 

## Release Strategy & Environments Design
`Github` will be a crucial tool for the deploying of development and UAT environments. A github workflow will be designed for each repository (frontend, backend, and infrastructure) with all the secrets and variables defined in the `.yml` files of each. Since all changes will be done in VSCode, they have to be committed and pushed to trigger the workflows and make sure everything is working properly. It is the glue between local code and Azure. The `var` and `secrets` will be defined in github secrets and variables. 

Additionally, part of the strategy is creating branching protection rules to the workflow of each repository. This is done to have more control over the pull requests. 

# Functional Requirements
* Dependencies requirements: Git, Node.js, Python, Flask, SQLAlchemy, SQLLite, Visual Studio Code, GitHub, Azure subscription, and Azure Service Principal
* New feature requirements: creating branching and release strategy.
* Configured and deployed github workflow for unification. 
* Deployed app to the cloud with development environment. 
* Creating unit and functional testing for the UAT environment.
* DB required for storing information about banking clients. 

# Interface Requirements
* User can navigate either to Skull or Accounts from the home page by just clicking a redirecting button. The same works for the Skull and Accounts page where the user can go back to the home page by just clicking a button. 
* Main interface: User can add bank accounts. When doing so, database will be updated with the new information. 

# Non-functional Requirements
## System Maintenance & Support
Keeping the following aspects updated will yield a better Banking System:
* Security
* Availability
* Reliability
* Recoverability
* Business continuity

Additionally, keeping all the dependencies up to date, debugging the system, and upgrading based on Application Insights is crucial.

# Software Modeling
## Use Case & Sequential Model

| Use Case Name | Register User|
| --- | --- |
| Summary | Bank API that allows users to add a bank account with their name, currency, and country as well as delete one. |
| Basic Flow | 1. The user starts in the home page 2. The user presses the Accounts button and is redirected to the Accounts page. 3. The user is able to click on add account. 4. The user is asked to provide name, currency, and country. 5. Account is successfully created and updated in the database. 6. If user wants to delete account just press the `delete account` button. 7. User can navigate back to home page by pressing the button `home`|
| Alternative Flows | 2. If the user does not navigate to Accounts, the user can press the Skull button and they will be redirected to that page. 3. The user can see the skull page and look at information about the db. 7. The user can navigate back to home page by pressing the button `home`|
| Preconditions | Be part of our banking system (have access)|
| Postconditions | The user can now navigate through the home page and create and delete accounts. |

# SQA Requirements
## Test Plan
* **Description**: Several tests will be performed while building the BE to make sure the web app is working properly. There will be functional and unit tests to ensure quality. Functional tests are perfomed to ensure overall functionality over business requirements while the unit tests are performed on a single element of the web application to make sure it is working as expected. 
* **Testing Approach**: The web app will undergo 5 functional tests (`test_get_accounts`, `test_dummy_wrong_path`, `test_create_account`, `test_update_account`, and `test_delete_account`) and 3 unit tests (`test_create_account`, `test_account_initial_balance`, and `test_account_update_balance`). Each test has imaginary scenarios to make sure that the web app is working properly before deploying. 
* **Testing Tasks to be performed**: The new tests added to functional tests are making sure that the updating and deleting accounts are working properly. This is done by assigning an account id to update, creating a response (either putting new information or deleting), and then asserting to see if the test is passed or not. Furthermore, the new tests added to the unit tests are testing the initial balance (done by creating a dummy account and asserting it a 0.0 balance) and testing updating the balance (done by creating a dummy account and assigning it a number for the balance, adding onto it, asserting it works, subtracting from it, and asserting that it works).
