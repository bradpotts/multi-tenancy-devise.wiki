## CDG Subengine Documentation

Multi-Tenancy engine with devise authentication is easy to incorporate into any project.

Documentation is in progress.

### Step 1 - Install CDG Subengine GEM
+ Install GEM: gem install subengine
+ Bundle File: gem 'subengine', '~> 0.9.9.4'
+ Run Command: bundle exec install

### Step 2 - Configure ActionMailer
+ Signup will fail if there's no mailer function.
+ Mailer is used for confirmation and password forget functions.

### Step 3 - Mount the Engine in your Routes File
+ Mount the Engine in your Routes File
+ mount Subengine::Engine, :at => '/'

### Step 4 - Constrain the routs you want secured
* Copy the **two** lines of code below.
* Insert routes you want secure in-between code below:
* constraints(Subengine::Constraints::SubdomainRequired) do
* end