As of version 2.1 MTDevise(2) has environment variables. Without this it will not work, we have a growing list of variables below with examples.
  
List of required variables:  
  
PHC_MTDEVISE_SENDER 
  
The MTDevise sender variable sets the Sent From field in the mailer sent to users for confirmation, activation and forgotten password links.  
  
The mailer function is set in the Devise config with the code below.  
  
	config.mailer_sender = ENV["PHC_MTDEVISE_SENDER"]  
  
Example of the environment variable.  
  
	PHC_MTDEVISE_SENDER = "no-reply@example.com"  