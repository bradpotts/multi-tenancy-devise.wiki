**Q: Can cdg-subengine be customized?**  
A: Yes by generating views into your main app. (See: [Generating Views](https://github.com/CoastDigitalGroup/cdg-subengine/wiki/Subengine-Generated-Views))  
  
**Q: Is cdg-subengine secure?**  
A: All user passwords are encrypted and cdg-subengine authenticates using [Devise](https://github.com/plataformatec/devise) gem.  
  
**Q: What is multi-tenancy app?**  
A: Multi-tenant applications, or multi-tenancy means one app/database holds the data for multiple users. Even though there's pro/cons to each side, we find this far more efficient over running multiple apps and database.   

**Q: Why and how we'll keep it going?**  
A: We got tired of setting up a multi-tenant authentication system for every app we build. This also has the added benefit, allowing us to work on a singular and way more robust codebase.

**Q: CoastDigitalGroup and software reliability?**  
A: We constantly run checks against bugs and security threats, all our production apps operate and rely on cdg-subengine. Everything we have is running off the stock gem with default views and minor modifications to layouts.