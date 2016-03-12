MTDevise will override devise default pathes.

The path for /signup:  
  
	http://example.com/sign_up
  
  
	mtdevise.new_user_session_path
  
  
	<%= link_to mtdevise.new_user_session_path do %>
		Signup for an Account Today!
	<% end %>