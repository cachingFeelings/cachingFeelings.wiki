# Sprint 1

### January 18th, 2024
- Participants: all team members
- Time: 12:30-1:00pm
- What was discussed:
  - Decided on a project idea
  - Decided on which software we will be using: github, google docs, miro, teams

### January 23nd, 2024
- Participants: all team members 
- Time: 12:45-2:30
- What was discussed:
  - Finalized features 
  - Finalized project name and created logo 
  - Divided work amongst group members 

### January 25th, 2024
- Participants: all team members 
- Time: 12:45-2:30
- What was discussed:
  - Reviewed features in detail 
  - Created user stories

# Sprint 2 

### February 13th, 2024
- Participants: all team members
- Time: 12:30-2:00pm
- Location: Eng Library 
- What was discussed:
  - Decided what to include in sign up page: decided on username, email, postal code (for location matching), birthday (for age matching), which questions to ask to match users appropriately and how to make dating preferences inclusive
  - Worked on high fidelity UI diagram together using Figma, polished the home page and landing page design

### February 15th, 2024
- Participants: all team members
- Time: 12:30-2:00pm
- Eng Library 
- What was discussed:
  - Set timeline for work completion and distributed work amongst members as follows:
    - Breanna: login/sign up front end 
    - Dingyuan: home page front end 
    - Dan: settings page front end 
    - Rahul: backend 
    - Joy: CI workflow 
  - Discussed which software we want to use for sequence diagrams. Debated between Mira, Milanote and markdown. Decided on markdown using mermaid d/t its simplicity. 
  - Discussed format of API requests for login: user posts username password, server recv, hash pass, and find user in db, once authenticated create a JWT for this session which the user uses for all incoming requests

# Sprint 3


### February 29, 2024
- Participants: all group members
- In Person + Some Members on Discord
- Time: 1230 - 230
- What was discussed:
  - Assessed the current progress plus reflected on the feedback from previous sprint
  - Went through the entire app and made a document of all the features that have been implemented and the ones that are remaining
  - Briefly touched on how to deploy the app (nothing concrete yet) 
  - In previous sprint we had an issue where the front end was sending data in a format the backend didn't accept. We had already decided to create an API document explaining how the endpoints work but we also introduced a new channel to Discord where we share any new API end point updates. 

- Action Steps Today:
  - Create an issue for all remaining features and assign them to the group members
  - Create the discord channel for API end points
  - Create the document for API end points

- ToDo before next meeting: 
  - Figure out how the distance matching feature would work like
  - Designs for the Community Page and the messaging feature
  - Figure out a way to set up the CD pipeline 

### March 4th, 2024
- Participants: Breanna, Rahul
- Discord
- Time: 630 - 10
- What was discussed:
  - Make a presentation of the presentation ideas google docs document all members have been asynchronously updating
  - Sort out problems that are not specific to our group and that other groups may run into as well to make presentation more valuable to everyone
  - Find a good way to present the problems we faced
  - Figure out why the front end tests failed so that we can present all problems with their solutions 


### March 5th, 2024
- Participants: all group members
- Engineering Library
- Time: 1230 - 2
- What was discussed:
  - Assess the current progress on the project and look at what issues have been worked on since last sprint
  - Discussed issues coming up with deploying on docker. We are using .env variables for the server and have to find out a way to use these in docker
  - Discuss the api changes needed for community and messaging feature
  - Discuss the branching strategy of one branch per issue
  - Figure out a way to upload images to the app

- Action Steps Today - 
  - Create and assign new issues for all the bugs

- Action Steps Before Next Meeting - 
  - Figure out the .env for docker and get CD pipeline started 
  - Figure out a way to deploy the client and server on the web so that the app can be accessed without having to run the project on localhost
  - Get the image upload part done


### March 10th, 2024
- Participants: all group members
- Discord
- Time 330-530
- What was discussed:
  - Went over how the image uploader works
  - Discussed the different options to deploy client and server on the web

- Action Steps 
  - Modify front end to use the image uploader
  - Modify messages feature to allow sending and receiving images
  - Deploy app on the web and set it up so that it works on the web


### March 12th 2024
- Participants: all group members
- Discord
- Time 1230 - 6
- What was discussed:
  - Figure out why the deployed client isn't connecting with the deployed server on the web
  - Fix all the bugs
  - Get all the documents ready