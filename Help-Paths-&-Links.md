MTDevise will override devise default pathes.

### The path for /signup  
  
Domain Example:
  
	http://example.com/sign_up
  
Rails Path:
  
	mtdevise.new_user_session_path
  
Example Code:
  
	<%= link_to mtdevise.new_user_session_path do %>
		Signup for an Account Today!
	<% end %>