## Software construction Concepts
* Object-oriented programming
* Exception Handling
* Event Handling
* Collections
* Concurrency

## High-level system architecture
<img src="https://user-images.githubusercontent.com/27498587/155525499-e603b68d-3032-4016-8f51-d0adec7e3f98.png" width="75%">

According to the above diagram, the frontend will be using the Backend API developed with Sprigboot to do the transactions. The proposed API endpoints support the main CRUD operations involving Cryptocurrencies, Users, Auctions and Bids. Springboot uses layered architecture with Model, Service, Controller layers.

To show the real-time cryptocurrency rates on the app, a public cryptocurrency API will be used in the frontend. And for setting the initial auction price, the same API will be used in the backend.

The backend and the database will be deployed in a cloud instance. The initial plan is to use the Heroku cloud service for the backend deployment.

## Database Models

The Entity Relation diagram and the logical database diagram of the application are as follows:

### Conceptual Model
<img src="https://user-images.githubusercontent.com/27498587/155526182-b2bc5e87-fa51-4da0-8b1d-4bab60058403.png" width="75%">

### Logical Model
<img src="https://user-images.githubusercontent.com/27498587/155526107-a910ee7d-9b12-42e8-9c61-8de2bfe00850.png" width="75%">











