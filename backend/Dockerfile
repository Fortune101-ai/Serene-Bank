# Stage 1: build with Maven
FROM eclipse-temurin:21-jdk-alpine AS builder

WORKDIR /app

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./

RUN ./mvnw dependency:go-offline -B

COPY src ./src
RUN ./mvnw package -DskipTests -B

# Stage 2: Production runner (JRE only - no compiler)

FROM eclipse-temurin:21-jre-alpine AS runner

WORKDIR /app

RUN addgroup --system --gid 1001 spring
RUN adduser --system --uid 1001 --ingroup spring springuser

COPY --from=builder /app/target/*.jar app.jar

USER springuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]