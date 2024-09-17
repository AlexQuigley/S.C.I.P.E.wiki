Welcome to the S.C.I.P.E wiki!
# `S.C.I.P.E.`
### `Smart Computer Interface for Protocol Execution`

S.C.I.P.E. is a discord bot written in JavaScript for UTD's EPICS discord. This bot is being built in conjunction with the TeamBuilder web application to automate the process of adding new students to the EPICS discord. The development goals for this bot are currently:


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