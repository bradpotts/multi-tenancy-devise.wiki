**Version 1.7.0**  
  
For further customization the accounts/index view has a dedicated layout view.  
/layouts/mtdevise/accountsindex.html.erb  
  
Run the below command and enter n (for no) "to override" the default views.  
** Caution saying y (yes) will override any custom changes made to mtdevise views.  
  
	rails generate mtdevise:views  


**Version 1.6.1**  
  
For additional user information v1.6.1 has a new database migration file called 20151231043439_add_firstname_to_mtdevise_accounts.rb  
  
	class AddFirstnameToMtdeviseAccounts < ActiveRecord::Migration
		def change
			add_column :mtdevise_accounts, :firstname, :string
			add_column :mtdevise_accounts, :lastname, :string
			add_column :mtdevise_accounts, :username, :string
		end
	end
  
To install re-run the command below to copy over the additional file.
  
	rake railties:install:migrations  
  
After testing in your development environment make sure to run the migration rake command.  
  
	rake db:migrate  
  
Optionally install and override default views.  
** Caution this will override any custom changes made to mtdevise views.  
  
	rails generate mtdevise:views  