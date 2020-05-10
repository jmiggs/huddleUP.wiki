# Architecture
HuddleUP is built on MERN stack: MongoDB, Express, React, and Node.js for an easy and fast deployment of a full-stack web application.

# Backend
* **MongoDB:** Document-based NoSQL database that is scalable and "MERNible"
* **Express:** Web Application Framework for Node
* **Amazon Web Services (AWS):** Cloud Computing Services
Users' informations and events will be stored as key-value pairs and within collections using MongoDB. This will provide better read performances, easier capability to retrieve related data within a database query, and make it possible to update related data within a single operation. Express allows us to write handlers to respond to HTTP verb requests for users and events and AWS will be used as a hosting service for our images and videos.

# Frontend
* **React:** Frontend Javascript Library
* **Node.js:** Javascript Runtime Environment
We will be using React's frontend Javascript library for building user interfaces and Node to configure our application's server providing us with the benefit of Javascript's asynchronicity, which will allow us to process two requests simultaneously (e.g. a user's information and an event's information).

# Challenges
* Fetching data using MongoDB and organizing it for display in frontend
* Implementing AWS as an images and videos hosting service
* Implementing an effective search
* Designing a responsive web and mobile application