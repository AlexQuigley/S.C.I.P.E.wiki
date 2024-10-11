![UTDesign-EPICS-logo-e1581450166490](https://github.com/user-attachments/assets/0ba815b7-738b-4319-9ea3-725f6554a16b)

1. [What Is SCIPE](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-is-scipe-designed-to-do)
2. [What Is SCIPE Designed To Do?](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-is-scipe-designed-to-do)
3. [How Does SCIPE Work?](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-problem-does-scipe-solve)
4. [Rules For Contributors](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-problem-does-scipe-solve)

## What Is SCIPE
SCIPE stands for: `S`_mart_ `C`_omputer_ `I`_nterface_ _for_ `P`_rotocol_ `E`_xecution_, and it is our discord bot we have written for UTD's EPICS discord server. SCIPE is being developed alongside the TeamBuilder web application which aims to automate the process of adding new students to the EPICS discord & GitHub repositories.  

## What Is SCIPE Designed To Do?
SCIPE is one part of a 3 part system consisting of the TeamBuilder web application, the GitAutoRepo application, and SCIPE the Discord bot. All three of these are working in conjunction to facilitate the automation process. The TeamBuilder application is the core of the entire project, this application takes an excel sheet with all of the student, project, and partner data and converts it into relational data structures using a Prisma schema, and then stores it all in an SQLite database. Once the file has been converted and an admin clicks the export button, TeamBuilder will relay the new student data to SCIPE and the GitAutoRepo via an API. Once received, both systems will populate the EPICS Discord server and GitHub repository respectively. 
 
## How Does SCIPE Work?
Once SCIPE has received the data from TeamBuilder, it will then parse this new data into several separate objects. We do this to translate the relational nature of the datasets from SQL relational tables into objects that can digitally represent the physical relations. These objects are: the Student Object, Group Object, and Partner Objects. With the new information properly structured, SCIPE now knows who to put where. Starting with the project groups, SCIPE will scan the current list of channels and the current list of roles in the server and check it against the list of projects it has been given. If a project is in the new dataset and not present in the discord server, a new channel and role will be created for it. If a project exists in the discord but is absent from the new dataset then the channel and role for that project will be removed. 

Once SCIPE has confirmed that all the projects are properly represented in the server, it will then go back through and start populating the server by sending out invites to the students that aren't already in the server. Once finished, it will go through the TeamBuilder data and start matching students to their groups by assigning them the role for their projects, thus allowing them access to the project specific text channel. This process runs in a loop for every new student that joins the discord, when SCIPE detects someone new has joined, it will run that username against the current dataset, if the student exists within the dataset then it will automatically give them the required role. 

Detailed file structure information and code setup can be found here: [**SCIPE Adv. File Structure**](https://github.com/AlexQuigley/S.C.I.P.E/wiki/SCIPE-Adv.-File-Structure)

## Rules For Contributors

1) _**Always Always Always Comment Your Code**_ - Lack of documentation can lead to bugs that would've been easily avoided.
2) **Don't Be Stupid** - Use common sense when pushing your code.
3) **Don't _Ever_ Force Push To Main** - If you do this, I will hunt you down myself and make you fix everything.
4) **All Pull Requests Must Be Reviewed By At Least _One_ Other Person** - This is to ensure the code has been properly analyzed before a a branch update.
5) **Use Of Stale Pull Requests Is _Prohibited_** - This is to help keep pull request documentation accurate.