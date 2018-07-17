RAS is a management system for SoftServe IT Academy.

Application designed in three main layers:
* **DAL **-- Data Access Layer. Provides access to database by Unit of Work and Repositories.
* **BLL **-- Business Layer Logic. Contains all business logic in methods grouped in services.
* **Web **-- ASP.NET Core 2.1 application. Contains controller with actions needed for frontend.
	Also contains Angular application.
Also solution contains **Infrastructure** project with some facilities that is not business logic. Like configuration DI for BLL services.