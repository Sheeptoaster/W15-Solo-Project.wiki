## API Route Overview

### Landing Page 
/ Landing Page


### Login And Signup
/login ---- Allows User to Login

/signup ---- Allows User to Signup

### Users  /api/users/profiles
/:userId ---- User Profile Dashboard

/:userId/update ---- Allows A User to Update Profile (Only Available to That User)

/:userId/delete ---- Allows A User to Delete Profile (Only Available to That User)

/:userId/checkins ----User Checkins

/:userId/checkins/:checkinId ---- More Details About Specific Checkin

/:userId/drinks ---- Overview of Drinks User has Tried


### Drinks /api/drinks
/ ---- Overview of Popular Drinks

/:drinkId ---- More Details About Specific Drink

/create ---- Add A Drink

/:drinkId/update ---- Update Details Of A Specific Drink

/:drinkId/delete ---- Remove A Drink


### Stores /api/stores
/ ---- Overview of Popular Stores

/:storeId ---- More Details About Specific Store (Display Recent Checkins At Location)

