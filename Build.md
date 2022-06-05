Make sure JDK is installed correctly. Binaries will be generated into the `target` directory inside the repo.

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
