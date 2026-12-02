FROM gradle:9.7.1-jdk17-alpine AS build

WORKDIR /workspace
COPY . .
RUN gradle --no-daemon bootJar -x test

FROM eclipse-temurin:17-jre-alpine

RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=build --chown=app:app /workspace/build/libs/shoplite.jar ./shoplite.jar

USER app
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
