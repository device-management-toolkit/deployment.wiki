# Key Libraries and Dependencies 
## TypeScript 
* A more maintainable version of JavaScript
* Any workable code in JavaScript applies to TypeScript as well 
* **React** is a TypeScript library  
* **Angular** uses TypeScript as a dependency 
## Golang 
* **Docker** implemented in Go. Used to build, test, and deploy applications. Containers have everything a software needs to run like libraries, tools, etc. 
* **Kubernetes** implemented in Go. Used for automating software deployment, scaling, and management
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
# CI/CD and E2E Flows (In Progress)