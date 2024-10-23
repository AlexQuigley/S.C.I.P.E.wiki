
![image](https://github.com/user-attachments/assets/414d2a94-899d-4fbd-9501-0e7cfc444da0)

### TODO:
- Convert SCIPE to typescript - Stephan & Bao
  * Stepan: working on commands
  * Bao: getAllFiles.js->.ts
- Build relational datastructure functions() `Finished`
- Test relational datastructures with dummy data `Finished`
- Convert SCIPE slash command functions to API calls
- Draw relational datastructure diagram 
- Fix TeamBuilder Website & add DOCUMENTATION FOR THE LOVE PLEASE 

### **Quick Access**
1. [What Is SCIPE](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-is-scipe-designed-to-do)
2. [What Is SCIPE Designed To Do?](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-is-scipe-designed-to-do)
3. [How Does SCIPE Work?](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-problem-does-scipe-solve)
4. [Rules For Contributors](https://github.com/AlexQuigley/S.C.I.P.E/wiki#what-problem-does-scipe-solve)



## What Is SCIPE
SCIPE stands for: `S`_mart_ `C`_omputer_ `I`_nterface_ _for_ `P`_rotocol_ `E`_xecution_, and it is our discord bot we have written for UTD's EPICS discord server. SCIPE is being developed alongside the TeamBuilder web application which aims to automate the process of adding new students to the EPICS discord & GitHub repositories.  



## What Is SCIPE Designed To Do?
SCIPE is a key component of a comprehensive three-part system designed to automate processes for the EPICS project. This system is composed of the TeamBuilder web application, the GitAutoRepo application, and SCIPE, the Discord bot. Each part works in unison to streamline the management of student teams and project data. At the heart of the system is TeamBuilder, which serves as the primary data management hub. It accepts an Excel file containing detailed information on students, projects, and partners, then converts this data into a relational structure using a Prisma schema. This data is stored in an SQLite database for further processing.

Once the data has been imported and processed, an administrator can trigger the export functionality in TeamBuilder, which sends the updated information to both SCIPE and GitAutoRepo via an API. TeamBuilder’s role is crucial, as it ensures that both SCIPE and GitAutoRepo are updated simultaneously, with SCIPE handling the population of the EPICS Discord server and GitAutoRepo managing project repositories in GitHub.
 


## How Does SCIPE Work?
When SCIPE receives new data from TeamBuilder, it processes the information by converting relational data from SQL tables into digital representations via objects: the Student Object, Group Object, and Partner Object. These objects allow SCIPE to interpret and act on the relationships between students and their projects. With the data organized into these objects, SCIPE can determine the appropriate actions required to structure the Discord server in line with the most up-to-date project information. SCIPE then compares the provided project data to the current Discord server configuration. If SCIPE detects a new project that does not already have an associated channel or role, it automatically creates it automatically creates new channels and roles, and removes those no longer present in the dataset.

Once SCIPE has ensured that all projects are correctly represented with their respective channels and roles, it moves on to populating the server with the appropriate students. SCIPE checks for students who are not yet members of the Discord server and sends them invitations to join. After students have accepted the invite and joined the server, SCIPE assigns each student the role that corresponds to their project group. This role assignment grants students access to the appropriate project-specific text channels.

This process runs continuously in the background, allowing SCIPE to dynamically manage the server as new students join. When SCIPE detects a new member, it cross-references the username with the dataset from TeamBuilder. If the student is found in the dataset, SCIPE automatically assigns the appropriate role, ensuring the student has access to the correct project channel.

Detailed file structure information and code setup can be found here: [**SCIPE Adv. File Structure**](https://github.com/AlexQuigley/S.C.I.P.E/wiki/SCIPE-Adv.-File-Structure)



## Project Contributors
**[Lead Dev]** - _[Alex Quigley](https://github.com/AlexQuigley)_  
**[Senior Dev]** - _[Stephan Antonyuk](https://github.com/stepan-antonyuk)_  
**[Senior Dev]** - _[Bao Nguyen](https://github.com/bnguyen1212)_  

**[Instructor]** - _Jeanie Arid_  
**[Instructor]** - _Taz Nakonecznyj a.k.a. The Tazmanian Devil_  
**[Mentor]** - _Sagar Dhaduk_  



## Rules For Contributors

### _**Always Always Always Comment Your Code**_
- Lack of documentation can lead to bugs that would've been easily avoided.
### **Don't Be Stupid** 
- Use common sense when pushing your code.
### **Don't _Ever_ Force Push To Main** 
- If you do this, I will hunt you down myself and make you fix everything.
### **All Pull Requests Must Be Reviewed By At Least _One_ Other Person** 
- This is to ensure the code has been properly analyzed before a a branch update.
### **Use Of Stale Pull Requests Is _Prohibited_**
- This is to help keep pull request documentation accurate.

