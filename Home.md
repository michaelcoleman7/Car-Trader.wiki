Welcome to the Car-Trader wiki!

### Developer Name:
 - Michael Coleman
### GMIT Number: 
 - G00347650

### App Name:
 - Car-Trader

## About:
Car trader is an angular application which allows user to buy and sell cars by uploading advertisements of their cars to the application, as well as view applications from other users who have listed their advertisements. Users can provide details of their vehicle e.g. price, make etc... as well as uploading an image from their computer which is stored on the advertisement.

### MongoDB and Mongoose
MongoDB used to store the databases hosted on mLab. Mongoose also used to allow upload to MongoDB. Connection to MongoDB is achieved using a node js server. The server allows to read,write,edit and delete from the mongoDB server

MongoDB - https://www.mongodb.com/
Mongoose - https://mongoosejs.com/

### Angular Routing
Routing is used in order to navigate across the application and it's components.
Angular Routing Docs - https://angular.io/guide/router

## User Guide - (How to Install)
  - Clone the repository - https://github.com/michaelcoleman7/Car-Trader
  - In Car-Trader folder, run -> npm install   (to install all dependancies)
  - In Car-Trader, run command ng serve
  - In another Terminal window, in Car-Trader folder, run cd Server,then run node server.js
  - Go to localhost:4200 in a browser url search bar. Application should display.
  ### OR
  **To host app on Server (note: bug when deleting while hosting on server for some reason, also bug when uploading large image to mongoDB while hosting on server, bugs dont occur hosting on localhost:4200)**
  - Replace steps 3,4 above with steps below
  - In terminal, cd from Car-Trader into the Server folder and run -> node server.js
  - Go to localhost:8081 in a browser url search bar. Application should display.

## User Guide - (How to Use)
 ## Toolbar 
  - navigation is done via the toolbar via buttons. buttons include listing an advert,viewing adverts and looking at the users adverts. Also a logo button is displayed in the top right navigating back to the homepage.
![Toolbar](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/toolbar.PNG)

 ## Components

 ### 1. Home
  - Home page is a basic homepage with a an advertisement banner and customer support details if the user is having troubles with their advertisement or have any inquiries.
![Homepage](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/home.PNG)

 ### 2. Create Advertisement
  - User must enter in all their cars information as well as a photo(converted and stored as a base 64 string). The user is unable to upload their advertisement if all criteria aren't met.(button hidden until all requirements met). Upon listing the advertisement the user is redirected to the homepage and the advertisement is uploaded to the database.(Note: Email and Password are used when editing/deleting ads and need to be known to user)
![Create Advertisement](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/create.PNG)

 ### 3. View Advertisements
  - User can view all advertisements stored in the database, including those they may have just created.(Note large/very high resolution Images may take longer to upload as upload is based on internet speed and larger/higher res images take up more space and therefore longer to upload)
![Create Advertisement](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/list%20advert.PNG)
 ### 4. Login
  - Users have to verify their email and password if they wish to edit or delete an advertisement, they have associated with their email. if matching details entered, user navigated to user ads component. otherwise message displayed informing them of incorrect login details.
![Login Page](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/login.PNG)

 ### 5. User Advertisements
  - User can view their adverts associated with their email, if they have successfully logged in, as well as access to edit and delete their existing adverts. Edit navigates user to Edit component, while delete removes the users ad from the database.
![List User Advertisements](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/list%20user%20advert.PNG)

 ### 6. Edit Advertisements
  - Edit Advertisements allows users to edit the current advert they have chosen and update all of its details.

![Edit Advertisement](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/update.PNG)

 - Advert updated in list advertisements

![Updated Information](https://raw.githubusercontent.com/michaelcoleman7/Car-Trader/master/src/Screenshots/updated%20advert.PNG)


