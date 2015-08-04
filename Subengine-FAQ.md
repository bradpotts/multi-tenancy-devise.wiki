**Q: Can cdg-subengine be customized?**  
A: Yes by generating views into your main app. (See: [Generating Views](https://github.com/CoastDigitalGroup/cdg-subengine/wiki/Subengine-Generated-Views))  
  
**Q: Is cdg-subengine secure?**  
A: All user passwords are encrypted and cdg-subengine authenticates using [Devise](https://github.com/plataformatec/devise) gem.  
  
**Q: What is multi-tenancy app?**  
A: A multi-tenant application, or multi-tenancy means one app/database holds the data of multiple users. Even though there's pro/cons to each side, we find this far more efficient over running multiple apps and database. Multi-tenancy can be achieved multiple ways, most popular is through multiple db schemas or the method we elected foreign key scoping.  