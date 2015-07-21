Does the Search function use a Get or Post?  Why?
Get - because it only needs to retrieve information and not store anything

How does the controller filter the movie results?
The controller creates a separate query to post results of the search to and displays it to console

How does the controller know if the user just pressed search (searched a blank query)?
The controller checks if searchString is Null or Empty and only if it is not then it will proceed to narrow down the query.  It also checks if a value is set for movieGenre before narrowing the field down.