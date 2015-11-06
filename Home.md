Welcome to the nodebb-plugin-newuser-invitation wiki!

Database Schema

'invitation:uid'

sorted set
value: email of invitee
score: user that sent invitation

'user:invitedBy'

sorted set
value: a uid
score: uid of user that invited the above uid
