# ---------- Stage 1: build the jar (JDK + Maven live only here) ----------
FROM maven:3.9.9-eclipse-temurin-17 AS build
WORKDIR /app

# Copy pom first so dependencies are cached between builds
COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
# Tests need a live MySQL; they run in the Maven/Jenkins phases, not in the image build
RUN mvn -B clean package -DskipTests

# ---------- Stage 2: small runtime image (JRE only) ----------
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S spring && adduser -S spring -G spring
COPY --from=build /app/target/*.jar app.jar
USER spring

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
