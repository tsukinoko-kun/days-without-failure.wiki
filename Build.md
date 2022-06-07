Make sure [JDK](https://www.oracle.com/java/technologies/downloads) is installed correctly.
Binaries will be generated into the `target` directory inside the repo.

Run the created Jar file using `java -jar {jar file name}`.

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

The only relevant binary is the Jar file.

If you start the server for the first time, an example configuration will be generated.
All related files (`config.yaml` and `.env`) must be located in the working directory, from where you want the server to start.
