# Movie researcher (Java, OMDb API and MySQL)

A Java console application that looks up movies in the [OMDb API](https://www.omdbapi.com/) and stores the results in a MySQL database. From a text menu you can search by title, year, actor or director.

Built as a course assignment in a 2024 Java course. The assignment brief is in [requirements.md](requirements.md) (Swedish), and a short write-up is in [documentation/personal_reflections.md](documentation/personal_reflections.md).

## Tech stack

Java 21, JDBC with MySQL Connector/J, org.json, dotenv-java, Maven.

## Running it

1. Get an OMDb API key and start a MySQL server.
2. Fill in the `.env` file in the project root: `OMDB_API_KEY`, `DB_USER`, `DB_PASSWORD`, `DB_DRIVER`, `DB_SERVER`, `DB_PORT` and `DB_DATABASE`.
3. Build and run `se.dsve.Main`, for example from your IDE, or with Maven:

   ```bash
   mvn compile exec:java -Dexec.mainClass=se.dsve.Main
   ```

## Status

Finished course assignment, not maintained. The `.gitlab-ci.yml` pipeline belongs to the course's GitLab grading setup and does not run on GitHub.
