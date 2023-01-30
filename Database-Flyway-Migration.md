# Migration Environment
FlyWay is being used in order to create migrations. Flyway is an industry leading database versioning framework that aims to unlock DevOps for the database. It strongly favors simplicity and convention over configuration.

## Initialize database
### Manual installation
1. Create system environment variables
* _BLP_DP_USER_
* _BLP_DB_PASS_
2. Download latest PostgreSQL and install it on default port (5432) as service.
3. Create user (should coincide with _BLP_DP_USER_).
3. Create business-lunch-provider-db with user and password (should coincide with _BLP_DB_PASS_).
4. Run Backend application. This way FlyWay will automatically create the required _blp_schema_ and apply migrations needed.
### Docker Compose
1. Run [docker-compose.yml](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/docker-compose/dev-apps-only/docker-compose.yml) _**database**_ service 
2. Run Backend application. This way FlyWay will automatically create the required _blp_schema_ and apply migrations needed.
# Migration versioning
Flyway adheres to the following naming convention for migration scripts:
**Prefix_Version__Description.sql**

Where:
* **Prefix** – The default prefix is V, which we can change in the above configuration file using the flyway.sqlMigrationPrefix property.
* **Version** – Migration version number. Major and minor versions may be separated by an underscore. The migration version should always start with 1.
* **Description** – Textual description of the migration. A double underscore separates the description from the version numbers.
Example: V1_1_0__my_first_migration.sql

**BLP project uses default versioning starting with V1_0_0__init_ddl.sql as first migration**
