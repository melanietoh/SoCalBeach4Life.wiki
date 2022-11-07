First, copy paste the User Registration into the end of the onCreate function for an activity that you are opening. This will create your login credentials so you can access other DB features.

Next, replace that User Registration with the User Login block. This uses your credentials to log in. 

Inside the successful login part of the if/else, you can place other DB calls (nested to ensure you are logged in when you call these DB functions)