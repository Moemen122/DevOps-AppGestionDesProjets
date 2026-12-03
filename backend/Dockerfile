# Image d'exécution légère (Java 17 JRE sur Alpine)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
# Le .jar est généré par Jenkins (mvn clean package -DskipTests)
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
