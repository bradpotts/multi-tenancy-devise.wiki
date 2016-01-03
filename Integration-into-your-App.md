User information can be inserted into your app using current_user or current_account helper methods.

Users Email  

    <%= current_user.email %>

Users Gravatar Image  

    <%= image_tag current_user.gravatar_url %>
  
Account Name  

    <%= current_account.name %>

Account First Name  

    <%= current_account.firstname %>

User's Last Name  

    <%= current_account.lastname %>

User's Username  

    <%= current_account.username %>

Subdomain  

    <%= current_account.subdomain %>
  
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