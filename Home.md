Welcome to the cheapride wiki!
1) login:
I wrote a stub for Login so it works without connecting to db for now. if you want to change it to real one, just uncomment the bean definition. 
/login?user=anything&password=anything
it returns an object user to you, User has two fields: 
name which is the name of user
tempValidKey: which is generated randomly, for a valid user, and it stores in db in user's record, so we can validate user with this code; after user logout or session expires, this tempValidCode should remove from db.
/register?firstName=anything&lastName=anything&user=anything&password=anyhtnig
it returns a string, done for successfuly registered, 400 for any db exception and 401 for username already exist
/delete?user=anything&password=anything
it returns deleted for successfuly deleted or 400 for db connection exception or 401 for userNotExist.


