# Architectural Requirements Document

## Architectural Design Strategy
### Decomposition Strategy
This strategy breaks the system up into smaller factors which makes reasoning large complex problems easier to maintain. This strategy will also allow for ease of reuasable code since the system will be decomposed into smaller parts. 

## Architectural Strategies
### Multitier Architecture
### Model-View-Controller 
MVC is mainly used for ease of control when working with GUIs (Frontend related). This will decompose the frontend by having models, views and controllers. This decomposition allows for views and controllers to be reusable and easily testable. 
### Service-Orientated Architecture
Since following the Decomposition Architectural Design strategy, the services orientated architecture works best at decomposing the system into different services. This will allow the system to be broken up into different services that can do certain tasks. In the context of Where is the power, scraping loadshedding data from different parts of South Africa is difficult as each munacapility has unique ways of presenting data at different times. This means that having different loadshedding scrapers work in parallel will keep our system running efficiently. This architecure also allows for seperation of concerns regarding business logic.




## Architectural Quality Requirements
### Mobility
The application should work anywhere and at anytime.
### Usability
The app should be usuable
### Reusability
The app should be reusable, such that users can use it more than once to find routes and access other services. 
### Efficiency 
The application should be able to provide the user of his needs without the user having to wait for the application for a long time. 
### Availabilty
An uptime of atleast 90% is expected of the system.
### Credibility
The user should be able to rely on the application to give accurate routes and accurate information on load shedding schedules. 
### Security
One shouldn't be able to sniff and steal another's personal data. 
### Scalability 
The application needs to expand to in order to provide services for more areas. The database should be scalable to allow more data to come in.


## Architrectural Design and Pattern

## Architectural Constraints

## Technology Choices
