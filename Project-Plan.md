## What Is EPICS?

UTDesign® EPICS is a service-learning program that allows students to work on real problems while
addressing the needs within the local or global community. Through this program, non-profit organizations
partner with a team of UT Dallas students to receive the technical expertise they need to solve a problem that
greatly benefits the community. 

## The Problem

Currently the process of adding the students to EPICS GitHub and Discord is time consuming, as everything is
done manually. Which means that it takes a long, precious time to send all the invites to students and is also
vulnerable to human error. The goal of our project is to reduce manual labor done by administration to assign
students to their corresponding GitHub repository and Discord channel/group. This will improve the efficiency
of EPICS management process.

Semester goals of the project are to use the data given from the teambuilder app and create an automated
system that will send invites to current users for GitHub and Discord to free up the time for administration. 

## Future Development

The long term development goals of the project include maintaining technical support for the project. As projects become
archived and new projects added, functionality should remain fully intact. Extra consideration should be given
to ensuring compatibility with Discord as the size of EPICS grows, numbers of active projects increase, and
number of unique roles in Discord increase in the near future. Purging roles or hosting own version of Discord
may be necessary to meet 250 roles constraint. Promote continuity, longitudinal memory, transfer of skills and
domain knowledge through communication between old and new members.  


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
