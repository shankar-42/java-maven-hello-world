# Java Maven Hello World

Simple console application built using Maven.

## Build

## Run Without Maven
Compile:
```bash
cd java-maven
javac src/main/java/com/example/HelloWorld.java
```
## Run:
```bash
java -cp src/main/java com.example.HelloWorld
```
## Run With Maven
Build:
``` bash
cd java-maven
mvn clean package
```
## Run:
```bash
java -jar target/hello-world-1.0-SNAPSHOT.jar
```
