What is the method that creates the initial values in the database?
AddOrUpdate

Why is it important to ensure that records are added only when they do not already exist?  Under what conditions would records already exist?
Records would already exist if they're in the DB.  It is important to make sure records aren't written if they already exist, especially when writing the defaults to make sure you are not adding the record to your database every time the program runs.

What two methods must you run to migrate your database forward and backward?
Up and Down