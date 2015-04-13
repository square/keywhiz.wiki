Keywhiz requires Java 8 and maven to build and run tests.

#### Starting the Server

The default configuration assumes PostgreSQL, so first install that (or change the config).

Assuming the default configuration, create a database `keywhizdb_development`. For PostgreSQL, use:

    $ createdb keywhizdb_development

Create a keywhiz database user. For a development system, a PostgreSQL user can be added using:

    $ createuser keywhiz

Test that it works:

    $ psql keywhizdb_development keywhiz
    psql (9.2.2, server 9.2.4)
    Type "help" for help.
    
    keywhizdb_development=#


From the base of the keywhiz repository, build the server:

    $ mvn package -am -pl server

**Note**: Keywhiz requires [JCE Unlimited Strength](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) for cryptography.  The build will fail-fast if these files are not installed.

Run any migrations:

    $ java -jar server/target/keywhiz-server-*-SNAPSHOT-shaded.jar preview-migrate server/src/main/resources/keywhiz-development.yaml
    $ java -jar server/target/keywhiz-server-*-SNAPSHOT-shaded.jar migrate server/src/main/resources/keywhiz-development.yaml

(Optional) Import some development data:

    $ psql keywhizdb_development keywhiz server/src/test/resources/server_test_data.sql

Start the server:

    $ java -jar server/target/keywhiz-server-*-SNAPSHOT-shaded.jar server server/src/main/resources/keywhiz-development.yaml

Access the UI by opening `https://localhost:4444/` in a browser. The development data provides a `keywhizAdmin:adminPass` account.