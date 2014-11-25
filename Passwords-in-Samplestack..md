In the Java middle tier, runtime credentials for MarkLogic database connections are all stored in gradle.properties.  You can change these values, but depending on when and what you do, various different sorts of things will go wrong.  For the time being, better methods for securing the app are left as an exercies.

There are four sets of usernames/passwords in use in Samplestack. These are distinct from the end-user application accounts of joeUser and maryAdmin.

* *marklogic.admin* -  if you start using Samplestack with a fresh, unsecured MarkLogic server, then Samplestack's build uses these credentials to CREATE the admin account.  Thereafter, it uses these credentials when it needs to run either `./gradlew dbinit` or `./gradlew dbteardown`.  This means that, before the first dbinit, you can change these values to secure the server with a different acccount.  It also means that if you're using a previously-secured server, these credentials must match the server's admin credentials.  
As part of the `dbinit` task, gradle crawls the files at database/security to create roles and users.  The three accounts below are actually created by the `dbinit` command from those files... so the credentials in gradle.properties should match the passwords in those files, or whatever they have been changed to since.
* *marklogic.rest.admin*  As part of `dbinit` the admin user makes the Samplestack application users.  One such user, this one, has the rights to administer the Samplestack database.  It is used to run `./gradlew dbconfigure`
* *marklogic.writer.user*  This user has write access to the database.  When somebody logs into Samplestack, the middle tier uses this account to do searches.
* *marklogic.guest.user*   This account has read-only access to a portion of the database.  When an unauthenticated user is working with Samplestack, this account connects to MarkLogic to search the corpus.



