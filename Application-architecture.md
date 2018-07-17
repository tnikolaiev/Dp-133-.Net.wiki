Application designed in three main layers:
* **DAL** -- Data Access Layer. Provides access to database by Unit of Work and Repositories.
* **BLL** -- Business Layer Logic. Contains all business logic in methods grouped in services.
* **Web** -- ASP.NET Core 2.1 application. Contains controller with actions needed for frontend.
	Also contains Angular application.
Also solution contains **Infrastructure** project with some facilities that is not business logic. Like configuration DI for BLL services.

![Simple structure image](https://raw.githubusercontent.com/tnikolaiev/Dp-133-.Net/master/Documentation/Images/RasPackageDiagram.png)
General structure.


The Web project uses BLL services to interact with data. BLL services returns and gets data as DTO objects. After web controller gets DTO it converts this DTO to ViewModel and returns it to response body.

BLL services gets data from DAL layer with Repositories. Data from DAL layer returns in Entities -- classes represents entry in database table. DAL interacts with database with Entity Framework Core with Pomelo.EntityFrameworkCore.MySql.

![Detailed structure image](https://raw.githubusercontent.com/tnikolaiev/Dp-133-.Net/master/Documentation/Images/RasClassDiagram.png)
Detailed structure. Describes classes relations in project. For example used only one group Entity, group DTO and GroupInfo view model.

