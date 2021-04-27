# Code Structure

***

## The Main Folders / Projects :

This Project Contains Three Main Projects, Two Main Folders :

### The Domain Project :

* Contains Database Classes

* Contains Interfaces Related To The Problem We are Tying To Solve 

### The Application Project :

* Contains The Interfaces For Managing The Models In The Domain Folder

* Contains Data Transfer Objects ( Used To Get Input From APIs, Forms ... etc  And Put Them Into The Model) 

* Contains The Wrappers Used To Present Data That you Get From The Context in A Better Way

### Web Application Project :

* Contains The MVC Files

* Contains The Implementation Of The Interfaces In The Application Project

* Contains Components Folder Where We'll be Putting Reusable Components

* Startup File Where We Setup The Services, Tools And Libraries