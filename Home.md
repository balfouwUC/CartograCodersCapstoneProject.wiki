``# Welcome to the CartograCodersCapstoneProject wiki!
## Final Design Report

---
## Table of Contents:
1. [Team Details and Abstract](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#1-team-details-and-abstract)
2. [Project Description](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#2-project-description)
3. [User Stories and Design Diagrams](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#3-user-stories-and-design-diagrams)
4. [User Manual](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#4-user-manual)
5. [Project Tasks and Timeline](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#5-project-tasks-and-timeline)
6. [ABET Concerns Essay](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#6-abet-concerns-essay)
7. [PPT Slideshow](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#7-ppt-slideshow)
8. [Expo Poster](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#8-expo-poster)
9. [Self-Assessment Essays](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#9-self-assessment-essays)
10. [Professional Biographies](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#10-professional-biographies)
11. [Budget](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#11-budget)
12. [Appendix](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki#12-appendix)
---
### 1. Team Details and Abstract
  - William Balfour
  - Elijah Hoorman
  - Natania Wittman
  - **Faculty Advisor:** Dr. Jilian Aurisano
    
**Project Abstract**
We intend to create a layered mapmaking software to assist those looking for a better way to organize location information. 
Take a standard navigation app, such as Google Maps or Ways. These applications will resize and restructure information as the user pans and zooms around the map. 
As this takes place, some information will even be hidden and revealed to the user contextually, based on the size. For example, highways may be shown on the map at full size,
but smaller streets may not be shown until the scale of the map reaches a certain point. The aim of this project is to give the same power to those looking to create 
their own maps, whether these be maps of real-life locations such as a university campus or an event venue, or a fictional place to be used by a writer or artist.

---

### 2. Project Description

The abstract of our project is written above in section 1. We wanted to do this project because we were looking for a specific collection of features that we felt like we could not find anywhere else. We wished there was a software product that allowed us to not only create and draw the base background of our map, but also allowed us to add all of the secondary details such as icons and text tags that could be displayed dynamically depending on the current magnification view level. Each of us on the team have worked in software development in the past, specifically using MVC .NET to create web applications, and we all have a personal interest in mapmaking, so we feel we had the opportunity to bring this idea to life.

---

### 3. User Stories and Design Diagrams

**User Stories:**

- As an author, I want to create a detailed, original map from scratch so that I can keep track of my storytelling and narrative better. 
- As a map designer, I want to be able to add multiple layers of information depending on zooming in and out, so that I can easily display differing levels of detail. 
- As a game developer, I want to be able to keep track of locations in a world I have created and the details and events at each location. 
- As an educator, I want to be able to view a location in more detail to coincide with my current lesson.

**Design Diagrams:**

_Design 0:_ The highest-level work flow of our app would be the below image: a user logs into the app and uploads the background image they want to use for the map, then adds any further information such as coloring, labels, icons, etc to the map until they have a finished product.

![D0 Diagram](https://i.imgur.com/FAOkVc3.png)

_Design 1:_ When a user adds map data, there would be many steps to this process, such as finding locations for the data, and informational variables. Afterwards, the data entered by the user must be saved so it can be reassessed by the user.

![D1 Diagram](https://i.imgur.com/5bmchn8.png)

_Design 2:_ Below is a basic mockup of what the map creation page could look like.

![D2 Diagram](https://i.imgur.com/vXJKMLr.png)

---

### 4. User Manual

You can see our full User Manual [here](https://github.com/balfouwUC/CartograCodersCapstoneProject/blob/main/GettingStarted.md)!

---

### 5. Project Tasks and Timeline

_**Task List:**_
- Research existing types of mapmaking and design softwares - Eli
- Investigate, through interviews and user feedback, what works and what doesn't regarding these softwares. - Eli
- Build a rough outline of the UI that contains all desired inputs- William
- Determine the necessary and appropriate drawing tools to create new maps and edit existing ones - William
- Develop the drawing tools necessary to create an original map or edit an existing map - William
- Develop the layering tools that allow a user to decide what is shown on a map based on zoom level or other factors - William
- Test the drawing and layering tools - Natania
- Determine the way that files should be input/output and stored -Natania
- Develop the file I/O tools necessary to import and export maps - Natania 
- Test the I/O tools - William
- Design a database and/or structure that can be used to store existing maps - Eli
- Develop the above database structure - Eli
- Test the database/data structure - Natania 
- Create tools to teach the user how to use the software - Natania 
- Document the code to ensure that it is more readable and scalable - Eli

**_Timeline:_**

- Research existing types of mapmaking and design softwares: 10/01 -> 12/01 
- Investigate, through interviews and user feedback, what works and what doesn't regarding these softwares: 11/01 -> 12/15 
- Build a rough outline of the UI that contains all desired inputs: 10/01 -> 12/01 
- Determine the necessary and appropriate drawing tools to create new maps and edit existing ones: 10/01 -> 11/01 
- Develop the drawing tools necessary to create an original map or edit an existing map: 11/01 -> 02/01 
- Develop the layering tools that allow a user to decide what is shown on a map based on zoom level or other factors: 01/01 -> 03/01 
- Test the drawing and layering tools: 02/15 -> 04/01 
- Determine the way that files should be input/output and stored: 10/01 -> 12/01 
- Develop the file I/O tools necessary to import and export maps: 12/01 -> 03/01 
- Test the I/O tools: 02/15 -> 04/01 
- Design a database and/or structure that can be used to store existing maps: 11/01 -> 01/01 
- Develop the above database structure: 01/01 -> 03/01 
- Test the database/data structure: 02/15 -> 04/01 
- Create tools to teach the user how to use the software 03/01 -> 04/15 
- Document the code to ensure that it is more readable and scalable: 03/01 -> 04/15

**_Effort Matrix:_**

_William:_ Build a rough outline of the UI that contains all desired inputs - 100% Determine the necessary and appropriate drawing tools to create new maps and edit existing ones - 40% Develop the drawing tools necessary to create an original map or edit an existing map - 40% Develop the layering tools that allow a user to decide what is shown on a map based on zoom level or other factors - 50% Test the I/O tools - 5%

_Eli:_ Research existing types of mapmaking and design softwares - 100% Investigate, through interviews and user feedback, what works and what doesn't regarding these softwares. - 100% Design a database and/or structure that can be used to store existing maps - 50% Develop the above database structure - 30% Document the code to ensure that it is more readable and scalable - 20%

_Natania:_ Test the drawing and layering tools - 5% Determine the way that files should be input/output and stored - 20% Develop the file I/O tools necessary to import and export maps - 40% Test the database/data structure - 5% Create tools to teach the user how to use the software - 30%

---

### 6. ABET Concerns Essay

For the most part, we believe our project, a mapmaking software, will not have too many legal, ethical, or environmental concerns. It will be a simple software for anyone to use individually that will not contain any kind of file sharing, cross-user interactions, or great resource-heavy maintenance. However, every project, no matter the size, has to come with some kind of constraints. First of all, we are a group of college students, so we are heavily restricted in what kind of software and tools we can use in developing this project. We will need to use only free-to-use languages, software, and tools to create the product. Additionally, we need to be aware of the possible security risks, because the software will involve uploading and downloading files. So while for the most part there is little risk in our software, we will need to be thoughtful about how we implement those features and where possible intrusion points might be. Finally, our final product could be considered a public service, since it will be free and open to anyone to use. Because of this, we need to make sure that the software is easy to use, accessible, and culturally sensitive to any possible users. Overall, we believe our project’s biggest constraint is time and effort, but we also have to take into account the possible economic, social, and security constraints that may arise.

---

### 7. PPT Slideshow

You can find our PPT slideshow [here](https://docs.google.com/presentation/d/1lFoAVyc0yNJFEMrHbqUJi_CA0COhQqvR69qh0hNYpkI/present?slide=id.p)!

---

### 8. Expo Poster

You can find our final expo poster [here](https://mailuc-my.sharepoint.com/:p:/g/personal/balfouwc_mail_uc_edu/EbsUOXNnejxCr9EsvNwIScEB2v5k9qGJuNDtTSGemZ32cg?e=GFnSmj)!

---

### 9. Self-Assessment Essays

You can find each of our Self-Assessment Essays [here](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki/Self%E2%80%90Assessment-Essays)!

---

### 10. Professional Biographies

You can find the professional biographies of each of our group members [here](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki/Professional-Biographies)!

---

### 11. Summary of Expenses

We made no purchases over the course of this project. We used free, open-source software such as paper.js over the course of development.

---

### 12. Appendix
**References**
- [paper.js](http://paperjs.org/)
- [ASP.NET v6](https://learn.microsoft.com/en-us/aspnet/core/?view=aspnetcore-8.0)
- [Pan and Zoom functions adapted from here](https://codepen.io/hichem147/pen/dExxNK)

**Evidence of Work**
*William*
*Semester 1*
- *Assignments 1-9*- 10 hours
- *Assignment 10*- 2 hours
- *Project Meetings W Advisor* - 1 hour
- *Project Meetings W Group* - 3 hours
- *Interviews* - 1 hour
 - [*Interview Results*](https://docs.google.com/document/d/1i7Ndmqehqvp0_hsGiH8HCh2Ql2_9ruu2M6wMhrfh7VQ/edit)
- *Research on mapmaking software*- 5 hours 
 - [*Examples of maps I made in researching*](https://drive.google.com/drive/folders/1KlxyCvFwPUup_kIsK5FGuDeTE9l-FAVi)
- *Research on js libraries*- 1 hour
- *Initial Commits and repository setup*- 2 hours
- *Homepage Styling and MapController*- 2 hours
- *Map Index Layout*- 5 hours
- *Add Basic Drawing Tools to Project*- 3 hours
- *Add Line Drawing and Eraser Tools*- 2 hours
- *Add Basic Text Tools*- 2 hours
- *Beautify Basic Text and Drawing Tools*- 2 hour
- *Add customizable palettes*- 2 hours
- *Pan and Zoom Functions*- 2 hours
- **Total for Semester 1**- 45 hours
*Semester 2*
- *Semester Assignments*- 10 hours
- *Refactor of Drawing Tools*- 10 hours
- *Develop Layering Tools*- 20 hours
- *Code Cleanup*- 3 hours
- *Application Testing*- 5 hours
- *Preparing for Design Presentations and Expo*- 5 hours
- **Total for Semester 2**- 53 hours
- **Total for the Year**- **98 hours**

***

**Evidence of Work**
*Elijah*
*Semester 1*
- *Assignments 1-9* ~ 10 hours
- *Assignment 10* ~ 2 hours
- *Project Meetings W Advisor* - 1 hour
- *Project Meetings W Group* - 3 hours
- *Database Research* ~ 3 hours
- *Research on js Libraries* ~ 3 hours
- *Initial Local Project Setup & Debugging* ~ 1 hour
- *Mapmaking Softwares Interviews and Feedback* - 5 hours
- [You can find the investigative interviews here](https://github.com/balfouwUC/CartograCodersCapstoneProject/wiki/Investigative-Interviews)
- *Initial Set Up of MySQL* ~ 2 hours
- *Getting MySQL Database to connect to the application* ~ 11 hours
- *Creating Database Structure* ~ 4 hours
- _*Database work from Semester 1 can be found in the TestingDatabase branch of the Github Repository_
- **Semester 1 Total**: ~45 hours

*Semester 2*
- *Semester Assignments* ~ 5 hours
- *Adding Download Functionality* ~ 3 hours
- *Switching to SQL Server, Setting Up New Database* ~ 3 hours
- *Entity Framework Core Research, Set Up, and Development* ~ 25 hours
- *Testing Database Functionality* ~ 2 hour
- *Preparing Design Presentation & Attending Expo* ~ 8 hours
- **Semester 2 Total**: ~45 hours

***

**Evidence of Work**
*Natania*
- *Semester 1 Assignments* ~ 10 hours
- *Semester 2 Assignments* ~ 5 hours
- *Project Meetings with Advisor* - 2 hours
- *Project Meetings with Group* - 5 hours
- *Research into Paper.js functionality* ~ 12 hours
- *Learning HTML structure* ~ 5 hours 
- *Relearning Javascript structures* ~ 3 hours
- *Development on file input systems* ~ 20 hours
- *Development on file output systems* ~ 5 hours
- *Preparing my PC and software to run the program* ~ 15 hours
- *Final Expo ~ 8 hours
- **Total**: ~90 hours