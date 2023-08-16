# Deployment 
* **Docker**: Used to build, test, and deploy applications. Containers have everything a software needs to run like libraries, tools, etc. 
* **Kubernetes**: Used for automating software deployment, scaling, and management 
# Key Libraries and Dependencies 
## xState 
* JavaScript library 
* Models states in applications (state management scenarios) 
* Components include states, events, transitions, hierarchical states, side effects, and visualization/debugging 
* Creates the opportunity to implement better code as these components help paint a strong picture of how the system will be operating in it's various different aspects 
## RxJS
* Also a JavaScript library 
* Works in handling asynchronous events, system event manipulations, data, and real time applications 
* It is another way to help create more refined code as it offers a way to better understand complex events that may take place within a system  
# MPS/RPS/RPC File Structures 
## MPS
* Main development section is the **src** drop down, most files regarding development will be there 
* Unique section of files is the **amt** category which deals with http handling, CIRA connections, and device connection 
## RPS
* Main development section is the **src** drop down, most files regarding development will be there 
* Unique section of files is the **stateMachine** category which deals with state machine activation, CIRA connections, amt passwords, networks, maintenance, errors, tls, wired and wireless functionalities, and more 
## RPC-Go
* RPC-Go is the version that is now supported over the original RPC-C. We have refactored the old RPC from C to Golang 
# Tools for Testing and Validation 
## Postman 
* The tool allows for API testing which allows us to test to see if we are generating the right responses from the specific API calls (GET, POST, DELETE). Open amt cloud toolkit's **mps** and **rps** both have a folders called "src", within them there is a "test" folder, and within that folder there is another subfolder called "collections". Here there is a collections.json file and a envionment.json file that can be imported into Postman to conduct the API tests. 
# CI/CD and E2E Flows
## E2E Flows 
* If you have access to the repo a good first step is to check it out (Private): https://github.com/open-amt-cloud-toolkit/e2e-testing
* This is for the nightly _automated_ E2E tests 
* To run an E2E test check out the repo, click on **_Actions_** on the top toolbar, then on the left hand side of the screen click on **_OpenAMT E2E_**, then hit the drop down **_Run Workflow_** and select the branch which you want to build and test 
* There are certain machines that have ACM and CCM pipelines that automate builds from different branches to ensure that the toolkit still operates properly 
* There are several .yml which help control the automation and flow of the E2E tests 
## CI/CD 
* Umbrella term for anything done in an automated fashion (Continuous Integration). Continuous Deployment the integrated material into production environment
# Helpful Links and Docs 
* Debug Environment Setup ([DebugEnvironmentSetup.md](https://github.com/open-amt-cloud-toolkit/open-amt-cloud-toolkit/files/11737448/DebugEnvironmentSetup.md))
