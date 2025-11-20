# Java Project

## Project Structure

```
├── bin/                    # Compiled .class files
├── src/                    # Source files
│   ├── main/
│   │   ├── java/          # Main Java source files
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── Main.java
│   │   └── resources/     # Application resources (config files, etc.)
│   └── test/
│       ├── java/          # Test source files
│       │   └── com/
│       │       └── example/
│       └── resources/     # Test resources
├── lib/                   # External libraries (JAR files)
├── docs/                  # Documentation
└── README.md
```

## Building and Running

### Compile
```bash
javac -d bin -sourcepath src/main/java src/main/java/com/example/Main.java
```

### Run
```bash
java -cp bin com.example.Main
```
