# Hacker's guide to POL (Post Office Location)

- Create database "pol" and user "pol" with password "password"
- Login MySQL with user "pol" and load Quartz schema (Quartz tables will be created)
- Build artefact: $M2_HOME/bin/mvn clean package -DskipTests
- Run application on localhost: $M2_HOME/bin/mvn jetty:run -Ddaemon=false
- Go to: http://localhost:8082/pol/admin/loadCsv to load ALL CSV files into database
- Go to web interface: http://localhost:8082/pol/app/locate/
- Go to Solr interface: http://localhost:8082/solr/admin/
