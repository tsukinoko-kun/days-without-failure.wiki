Make sure [JDK](https://www.oracle.com/java/technologies/downloads) (≥17) is installed correctly.

### IntelliJ IDEA

1. Open the repo using IntelliJ.
1. Run the Maven Script `package`

### No IDE

#### Linux

```bash
./mvnw package -f pom.xml
```

#### Windows

```powershell
.\mvnw.cmd package -f pom.xml
```

## Installation

Binaries will be generated into the `target` directory inside the repo.

Run the created Jar file using Java to start the server

```powershell
java -jar days-without-failure.jar
```

The only relevant binary is this Jar file, you can move it wherever you want.
If you start the server for the first time, an example configuration will be generated.
All related files (`config.yaml` and `.env`) must be located in the working directory, from where you want the server to start.
