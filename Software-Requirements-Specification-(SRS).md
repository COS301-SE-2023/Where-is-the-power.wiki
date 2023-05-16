# Introduction
Where is the power, is a mobile and desktop app that navigates users through these dark times in South Africa. Loadshedding is inconveniencing a lot of South Africans, especially on the roads. Where is the power aims to assist South Africans avoid traffic, plan their day, find areas that have electricity, inform communities of surprise power outages in local areas and more. 

By means of a map, areas will be coloured in on the map to indicate the status of loadshedding and any other power related issues. Navigating routes that are not impacted by loadshedding is a must, especially when trying to get home. Statistics will be used to identify what the areas' average uptime is and more.

## Class Diagram

## User Story
- ### Normal user
   - This user interacts with the maps.
   - Able to navigate through roads, where loadshedding is not happening.
   - View the statistics of areas around them.
   - See reports(e.g. Stolen cables) that are happening in Areas.
- ### Registered User
   - Everything a normal user can do.
   - This user can report problems in an area, while a normal user can not.
   - Receives push-notifications (mobile).

# Functional Requirements
## Use Cases
### Service Contracts
## Requirements
- Open maps with loadshedding colours overlay
   - Colour overlay
   - Getting load shedding times for areas
   - Average uptime of an area
   - Click on area
   - Display load shedding INFO
   - Transition colour area for when load shedding 
- Report power issues for an area 
   - Report area down
   - Show where power is having trouble unrelated to Load shedding
   - Heatmap of reports
   - A report is valid for 30 minutes and requires a new report
   - Ask user if report is still valid

- Navigation
   - ETA based on loadshedding
   - Route alterations to avoid load shedding

## Subsystems

# Architectural Requirements
## Quality requirements
## Architectural Patterns
## Design Patterns
## Constraints

# Technology Requirements
