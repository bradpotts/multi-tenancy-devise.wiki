As of version 1.8.0 mtdevise has improved layouts customization abilities.  
    
#### Generate/Regenerate Views
(Note: On file exist prompt use n for No so existing file customizations will not be overwritten.)   
  
	rails generate mtdevise:views  
  
#### Custom Layouts Location
  
Mtdevise will generate a mtdevise folder located in your apps layouts location    
  
	/views/layouts/mtdevise
  
#### Custom Layout Description	
  
  
	**accountsindex.html.erb**  
	-- User's acounts list page directly after a subdomainless signin from app's domain.  
  
  
	**signin.html.erb**  
	-- This layout covers all user signin (account login) pages.  
  
  
	**signup.html.erb**  
	-- This layout covers all user signup (account registration) page.  
  
  
**Note: accountedit.html.erb is phased out for useredit.html.rb and can be removed.**  
  
  