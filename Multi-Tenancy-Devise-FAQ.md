**Q: Can multi-tenancy-devise be customized?**  
A: Yes by generating views into your main app. (See: [Generating Views](https://github.com/PHCNetworks/multi-tenancy-devise/wiki/App-Integration-Generate-Views) & [Layout Views](https://github.com/PHCNetworks/multi-tenancy-devise/wiki/App-Integration-Layouts-(Views)))  
  
**Q: Is multi-tenancy-devise secure?**  
A: All user passwords are encrypted and multi-tenancy-devise authenticates using [Devise](https://github.com/plataformatec/devise) gem.  
  
**Q: What is multi-tenancy app?**  
A: Multi-tenant applications, or multi-tenancy means one app/database holds the data for multiple users. Even though there's pro/cons to each side, we find this far more efficient over running multiple apps and database.   

**Q: Why and how we'll keep it going?**  
A: We got tired of setting up a multi-tenant authentication system for every app we build. This also has the added benefit, allowing us to work on a singular and way more robust codebase.

**Q: PHCNetworks and software reliability?**  
A: We constantly run checks against bugs and security threats, all our production apps operate and rely on multi-tenancy-devise. Everything we have is running off this stock gem with modifications to views and layouts.