Application designed in three main layers:
* **DAL** -- Data Access Layer. Provides access to database by Unit of Work and Repositories.
* **BLL** -- Business Layer Logic. Contains all business logic in methods grouped in services.
* **Web** -- ASP.NET Core 2.1 application. Contains controller with actions needed for frontend.
	Also contains Angular application.
Also solution contains **Infrastructure** project with some facilities that is not business logic. Like configuration DI for BLL services.

![Simple structure image](http://drive.google.com/uc?export=view&id=1BjZxmGsobyCjY_9rxfVF9ed0MaJeNXlw)
General structure.


The Web project uses BLL services to interact with data. BLL services returns and gets data as DTO objects. After web controller gets DTO it converts this DTO to ViewModel and returns it to response body.

BLL services gets data from DAL layer with Repositories. Data from DAL layer returns in Entities -- classes represents entry in database table. DAL interacts with database with Entity Framework Core with Pomelo.EntityFrameworkCore.MySql.

![Detailed structure image](drive.google.com/uc?export=view&id=1QKcA-seWYHesjrSxcNaF286KAtq2-5_7)
![Detailed structure image](https://doc-0o-04-docs.googleusercontent.com/docs/securesc/s67nsrpvfpfjdimg00r3i693s19i6tca/4e2uqjle1creaoh46snsp5tst0leq8vr/1531814400000/08885516755791006320/08885516755791006320/1QKcA-seWYHesjrSxcNaF286KAtq2-5_7?e=view)
Detailed structure. Describes classes relations in project. For example used only one group Entity, group DTO and GroupInfo view model.

