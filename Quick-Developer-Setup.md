## Dev Installation & Setup
This is the basic installation needed to develop and run SCIPE 
1) **Install these dependencies:** (If having issues, follow the **_Setup Tutorial_** [^1] video)
```
# discord.js - Discord API for JavaScript
npm install discord.js

# nodemon - For auto-updating the bot instead of needing to re-start it all the time
npm install -g nodemon

# dotenv - For making environment variables, added security
npm install dotenv
```

2) **Clone the [SCIPE GitHub repository](https://github.com/AlexQuigley/S.C.I.P.E.git) to your computer.** Once done, add a new file called '.env' to use for storing IDs [^2]. Create three values as so:

***[NOTE]**: _If you are not planning on running SCIPE from your local machine then you can skip this step_  
```
TOKEN = <Bot Token>         
GUILD_ID = <Server ID>      
BOT_ID = <Bot ID>           
```

3) **Initalize package.json** by opening the VS code terminal and run `npm init -y`. This will build the package.json file, open it and make sure it looks just like this: 

***[NOTE]**: _If you already have the package.json file in your local repository then you can skip this step_ 
```
   {
     "name": "scipe",
     "version": "1.0.0",
     "description": "S.C.I.P.E.  Smart Computer Interface for Protocol Execution",
     "main": "src/index.js",
     "scripts": {
       "test": "echo \"Error: no test specified\" && exit 1"
     },
     "keywords": [],
     "author": "",
     "license": "ISC",
     "dependencies": {
       "discord.js": "^14.16.2",
       "dotenv": "^16.4.5"
     }
   }
```
4) Assuming everything is correct, the bot should startup when you run `nodemon` or `node src/index.js` in the terminal. ([^3]) ([^4])
