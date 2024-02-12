# Installations

### NodeJS For JavaScript Libraries and Dependencies
To get started with helping to contribute in this project you must first install [node.js](https://nodejs.org/en). 
This repository currently runs on node version 20.11.0 LTS.

<p align="center">
   <a href="https://nodejs.org/en">
      <img width=118 src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Node.js_logo.svg/590px-Node.js_logo.svg.png" alt="Node.JS Version 20.11.0 LTS">
   </a>
</p>
<p align="center">
            Please click the image to be redirected to the Node.JS Download Page.
</p>

Youtube Guide: [How to Install Node JS (Youtube)](https://www.youtube.com/watch?v=06X51c6WHsQ&ab_channel=ProgrammingKnowledge)

Download Node for your current platform.

```cmd
node --version
```

Please also run npm --version so you can check if you have the latest node package manager version
```cmd
npm --version
```

The command prompt should display the version of node.js for example ```v20.11.0```.
If you get this return message that means you have successfully set up node.js, otherwise you must attempt to install node.js again.

### Docker Installation For Containerization

<p align="center">
   <a href="https://www.docker.com/products/docker-desktop/">
      <img width=118 src="https://www.svgrepo.com/show/349342/docker.svg" alt="Docker Website">
   </a>
</p>
<p align="center">
    Please click the image to be re-directed to the Docker Download Page
</p>

Youtube Guide: [How to Install Docker (Youtube)](https://www.youtube.com/watch?v=XgRGI0Pw2mM&ab_channel=ProgrammingKnowledge2)

Ensure that you create a docker account and link it to your github.

### Installing Git For Version Control
<p align="center">
   <a href="https://git-scm.com/downloads">
      <img width=118 src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Git_icon.svg/1024px-Git_icon.svg.png" alt="Git Icon">
   </a>
</p>
<p align="center">
    Please click the image to be re-directed to the Git Download Page
</p>

Youtube Guide: [How to Install Git](https://www.youtube.com/watch?v=4xqVv2lTo40&ab_channel=TravelsCode)

We'll be using Git/GitHub Desktop for our version control. If you feel like you require a more GUI orientated approach to version control please install GitHub Desktop [here](https://desktop.github.com/).

Youtube Guide: [How to Install GitHub Desktop](https://www.youtube.com/watch?v=3JdDAJ2YPeU&ab_channel=TechPedia-HowtoTech)

# Setting up

After installing everything which is required, please visit the repositories code section and clone the repository.

### Running Programs Locally 

1. Open up Git on your local machine.
2. Go to the directory which you wish to clone the repository on to.
3. Enter this into git: ```git clone https://github.com/Entropic-Visio/SWE-Pioneers.git```
4. After installing the repository locally please run this command in the bash terminal ```npm install```. This command will install node.js dependencies so you can work on the modules on your local device.
5. Ensure that you are located in the SWE-Pioneers directory and run the following command ```npm run dev``` to run the project. 
Notice that we are using Nodemon. Nodemon functionality is to reload the code when you have made changes and saved them, this allows for a rapid development and removes a big time waste which is re-running the code.
6. After running the program you should see this as an output, this shows that you have successfully ran the code.
```bash
> swe-pioneers@1.0.0 dev
> nodemon src/index.js

[nodemon] 3.0.3
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,cjs,json
[nodemon] starting `node src/index.js`
app listening on http://localhost:5000
```
Please click on ```http://localhost:5000``` to see the website which is currently being ran.

### Running Programs using Docker
1. First go to the directory where you have cloned the repository. 
2. Open up the terminal in the directory
3. Enter the command: 
```docker-compose up```

The output should display:
```
 ✔ Container front_end  Created                                                                                                                                                                                                                                            0.0s 
Attaching to front_end
front_end  |
front_end  | > swe-pioneers@1.0.0 start
front_end  | > node src/index.js
front_end  |
front_end  | app listening on http://localhost:5000
```
4. To view the website just click on http://localhost:5000


