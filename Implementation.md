# System Implementation 

## Backend

* The backend is built using Springboot. 
* The database is set up to be auto-generated using hibernate and Spring Data JPA according to the models defined in the backend.

![image](https://user-images.githubusercontent.com/27498587/169203469-c6156093-90d9-4351-b33d-81fe424fa3c7.png)

* Required API endpoints were identified in the initial phase of the project, and the list of endpoints is as follows:

  - Admin Endpoints

    |      |                              | Request data             | Response data(JSON)  | Description                      |
    |------|------------------------------|--------------------------|----------------------|----------------------------------|
    |      | **api/admin/auctions**       |                          |                      |                                  |
    | POST | /                            | Auction(body)            | Auction              | Start/Schedule auction           |
    | PUT  | /{id}                        | AuctionState(QueryParam) | Auction              | End or Cancel Auction            |
    | GET  | /{id}/bids                   | N/A                      | List<Bid>            | Get Bids by Auction Id           |
    |      | **api/admin/cryptocurrency** |                          |                      |                                  |
    | GET  | /                            | N/A                      | List<Cryptocurrency> | Get all cryptocurrencies         |
    | GET  | /{id}                        | N/A                      | Cryptocurrency       | Get Cryptocurrency details by Id |
          
  - Default User Endpoints
          
    |        |                    | Request data                              | Response data(JSON) | Description                             |
    |--------|--------------------|-------------------------------------------|---------------------|-----------------------------------------|
    |        | **api/auctions**   |                                           |                     |                                         |
    | GET    | /                  | N/A                                       | List<Auction>       | Get all auctions                        |
    | GET    | /{id}              | N/A                                       | Auction             | Get Auction by Id                       |
    | GET    | /{id}/bids         | UserId (Authentication Header)            | List<Bid>           | Get Logged in user’s bids by Auction Id |
    | POST   | /{id}/bids         | Bid(body), UserId (Authentication Header) | Bid                 | Place a bid for auction                 |
    | DELETE | /{id}/bids/{bidId} | UserId (Authentication Header)            | N/A                 | Cancel a logged in user’s Bid           |
    |        | **api/me**         |                                           |                     |                                         |
    | GET    | /                  | N/A                                       | User                | Get logged in user’s details            |

* To get the real-time values of the Cryptocurrencies, CoinGecko API was used (Example: https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd). The same method was used when creating auctions.
* For all the methods in the controller layer and service layer, Unit tests are written to test the basic functionality. Junit and Mockito were used for testing.

## Frontend (Android App)

* The frontend is built with AndroidStudio.
* The API endpoints were used in the frontend using Retrofit2
* For the main user activities, the layouts were designed using XML.

  * Admin
    1. Top cryptocurrencies view
    2. Create an auction view
    3. Ongoing auctions view
    4. Auction details view<br><br>
      <img src="https://user-images.githubusercontent.com/27498587/169159604-3d381838-fd36-4f98-95dc-145f9e5a8a9a.png" width="20%">
      <img src="https://user-images.githubusercontent.com/27498587/169159272-8783d9ae-6206-4b21-8749-a87fd45ad1a8.png" width="20%">
      <img src="https://user-images.githubusercontent.com/27498587/169159744-2823b032-80b7-4e12-9a28-25ced3962e3a.png" width="20%">
      <img src="https://user-images.githubusercontent.com/27498587/169159304-108fcf37-4465-49bf-a414-8a8d75a0a965.png" width="20%">

  * Normal User
    1. Ongoing auctions view
    2. Place Bid view<br><br>
      <img src="https://user-images.githubusercontent.com/27498587/169159744-2823b032-80b7-4e12-9a28-25ced3962e3a.png" width="20%">
      <img src="https://user-images.githubusercontent.com/27498587/169159360-501dfef2-7479-43ba-8c7d-a9fb5224c8b5.png" width="20%">
