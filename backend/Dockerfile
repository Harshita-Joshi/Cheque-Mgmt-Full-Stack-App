# ---- Stage 1: Build ----
FROM maven:3-eclipse-temurin-21 AS build

WORKDIR /workspace/app

# Copy only pom.xml first for dependency caching
COPY pom.xml .

# Pre-download dependencies to leverage Docker cache
RUN --mount=type=cache,target=/root/.m2 mvn dependency:go-offline

# Now copy source and build
COPY src ./src

RUN mvn install -DskipTests

RUN mkdir -p target/dependency && \
    JAR_FILE=$(ls target/*.jar | head -n 1) && \
    cd target/dependency && jar -xf ../$(basename "$JAR_FILE")


# ---- Stage 2: Runtime ----
FROM eclipse-temurin:21-jdk-alpine

ENV APP_HOME=/opt/backend
WORKDIR $APP_HOME

# Create non-root user (recommended for security)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

VOLUME /tmp

ARG DEPENDENCY=/workspace/app/target/dependency

COPY --from=build ${DEPENDENCY}/BOOT-INF/lib     $APP_HOME/app/lib
COPY --from=build ${DEPENDENCY}/META-INF         $APP_HOME/app/META-INF
COPY --from=build ${DEPENDENCY}/BOOT-INF/classes $APP_HOME/app

ENTRYPOINT ["java", "-cp", "/opt/backend/app:/opt/backend/app/lib/*", "com.sample.chequebackend.ChequeMgmtBackendApplication"]

