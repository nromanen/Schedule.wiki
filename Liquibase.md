# * TO CREATE DATABASE STRUCRURE WITHOUT DATA:

1. Create new database
2. Uncomment lines:
  "- include:
     file: db/changelog/start_database_structure_changelog.yaml"
in resources/db/changelog/db.changelog-master.yaml
3. Run Tomcat (Liquibase will create database structure)

# * TO RESTORE FROM SQL FILE:

1. Create new database;
2. Configure scripts/pgsql_restore.sh
3. Run "pgsql_restore.sh file.dump" from scripts folder
4. Run Tomcat (Liquibase will update database to needed state)

# * TO CREATE CHANGELOG WITH ENTITY CHANGES:

1. In resources/hibernate.properties set hibernate.hbm2ddl.auto=none
2. Run "gradle liquibaseDiffChangelog" in terminal
3. You can find all generated ChangeLogs in resources/db/changelog
4. Check if Liquibase generate valid changes
5. Append checked/fixed changes to current changeLog file resources/db/changelog/changeset/(version)/db.changelog-(version).yaml
6. After all don't forget to change back hibernate.hbm2ddl.auto=validate

# * RULES
***
- One change per one ChangeSet
***
- Provide Rollbacks for all changes
***
- Don't commit generated changeLog files. Use them as base for manually created changeLog


