## What Is EPICS?

[UTDesign®](https://utdesign.utdallas.edu/)'s [EPICS](https://epics.utdallas.edu/) course is a service-learning program that allows students to work on real problems while addressing the needs within the local or global community. Through this program, non-profit organizations partner with a team of UT Dallas students to receive the technical expertise they need to solve a problem that greatly benefits the community. 

## The Problem

Currently the process of adding the students to EPICS GitHub and Discord is time consuming, as everything is done manually. Which means that it takes a long, precious time to send all the invites to students and is also vulnerable to human error. The goal of our project is to reduce manual labor done by administration to assign students to their corresponding GitHub repository and Discord channel/group. This will improve the efficiency of EPICS management process.

Semester goals of the project are to use the data given from the TeamBuilder app and create an automated system that will send invites to current users for GitHub and Discord to free up the time for administration. 

## Planned Development

The requirements of the project are to reduce the labor of manually processing all of the users to be added to the Discord channel and GitHub Repository. The current semesters plan is to automate the process of adding students to the GitHub and Discord by sending invites to each user's account after they are assigned to their respective teams in the TeamBuilder app. The explicit deliverables to be completed by the end of the semester are to set up the API connection from the TeamBuilder database that contains the user information to the EPICS discord and GitHub and process that data to automatically remove and assign roles to the corresponding semester and class.

### Planned Tasks:

#### API Integration:
> Establish API connections between the Teambuilder app and both GitHub and Discord platforms. This includes retrieving student data from the Teambuilder database and using this data to send invitations automatically.


#### Role Assignment: 
> Implement logic to assign or remove roles in GitHub repositories and Discord channels based on students' semester, course, and team data.

#### Database Schema Design:
> If needed (and we will need it) add, redesign, or change a database schema. So that DB can store required information. This information can be such a student ID/NetID, team id, and their GitHub username and so on. 

#### Error Handling System:
> Begin implementing basic error detection to notify administrators of any issues during the invitation process. This initial version will focus on detecting failed API calls or incomplete team assignments.

#### Prototype Invitation Tracking:
> Develop a basic prototype for tracking whether students have accepted GitHub or Discord invitations.


## Future Development

By the end of the semester, we intend to deliver a conceptual design and a working prototype of the both automated systems, focusing on the API integrations with the TeamBuilder web application and basic error handling features. For future semesters, teams should focus on enhancing the system’s robustness, adding more user capabilities, and more advanced error handling and possibly error correction. The long term development goals of the project would be to maintain technical support for both the GitHub automation and SCIPE. As projects become archived and new projects added, functionality should remain fully intact. Extra consideration should be given to ensuring compatibility with Discord as the size of EPICS grows, numbers of active projects increase, and number of unique roles in Discord increase in the near future. Purging roles or hosting own version of Discord may be necessary to meet 250 roles constraint. Promote continuity, longitudinal memory, transfer of skills and domain knowledge through communication between old and new members.  


### Current Long-Term Development Goals:  
#### Automated Student Assignments:  
> Develop a fully automated system that, once students are assigned teams in the Teambuilder app, immediately adds them to the appropriate GitHub repositories and Discord channels without manual intervention.  
 
#### Detect Teams Changes:  
> Ensure that any changes to teams made in the TeamBuilder app automatically update in both GitHub and Discord. Keep both platforms in sync with the current team structure.  

#### Error Detection and Notification System:   
> Create a system that detects and handles errors in the assignment process (e.g., failed API calls) and sends notifications to administrators to resolve issues.  
#### Detect Student Error:   
> If invitation to GitHub or Discord was send to all students, but the number of people in the GitHub or Discord doesn’t match to number of people in the team, send email to administrators and team members that some of them didn’t accept the invites.   
#### Long-Term Data Storage and Analytics:   
> Implement a system to store team and student data long-term, allowing for historical analysis of project team structures, participation, and outcomes for improving future course management.   


