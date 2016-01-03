User information can be inserted into your app using current_user or current_account helper methods.

User's Email - current_user.email  

    <%= current_user.email %>

Gravatar Image - current_user.gravatar_url  

    <%= image_tag current_user.gravatar_url %>  
  
Account Name -  current_account.name  

    <%= current_account.name %>

User's First Name - current_account.firstname  

    <%= current_account.firstname %>

User's Last Name - current_account.lastname  

    <%= current_account.lastname %>

User's Username - current_account.username  

    <%= current_account.username %>

Subdomain - current_account.subdomain  

    <%= current_account.subdomain %>
  
Some Examples

Gravatar Image  
    <%= image_tag current_user.gravatar_url %>
	
User First & Last Name  
    <%= current_account.firstname + ' ' + current_account.lastname  %>
  
Main application login is done using the users email and password in the users table. Additional information like Account Name, First Name, Last Name and Username is processed by the associated Accounts table.
  
**User Fields**  
-- Email  
-- Password  
  
**Accounts Fields**  
-- Account Name  
-- First Name  
-- Last Name  
-- Username  
-- Subdomain  