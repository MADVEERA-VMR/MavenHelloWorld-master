## Maven HelloWorld - Tomcat Deployment

This project contains a `webapp` module packaged as a WAR and now includes Maven Tomcat plugin support.

### Build

```powershell
mvn clean package
```

### Run on embedded Tomcat (via Maven)

```powershell
mvn -pl webapp -am tomcat7:run
```

Open:

- `http://localhost:8081/webapp/`

To use a different port:

```powershell
mvn -pl webapp -am -Dtomcat.port=9090 tomcat7:run
```

### Deploy WAR to external Tomcat

```powershell
mvn -pl webapp -am package
```

Then copy:

- `webapp\target\webapp.war`

into your Tomcat `webapps` folder and start/restart Tomcat.
