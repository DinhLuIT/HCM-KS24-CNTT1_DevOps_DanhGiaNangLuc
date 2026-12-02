#em sử dụng macbook nên không thể chạy được alpine và adduser như các máy windows do lỗi môi trường
# GIAI DOAN BUILD
FROM gradle:8.5-jdk17 AS builder
WORKDIR /app

COPY build.gradle* settings.gradle* gradlew ./
COPY gradle ./gradle

RUN ./gradlew dependencies --no-daemon || return 0

COPY src ./src
RUN ./gradlew bootJar --no-daemon -x test

# CHAY
FROM eclipse-temurin:17-jre-jammy

WORKDIR /app

RUN groupadd -g 1001 appgroup && \
    useradd -u 1001 -g appgroup -m -s /bin/bash appuser

COPY --from=builder --chown=appuser:appgroup /app/build/libs/*.jar app.jar

USER 1001:1001

EXPOSE 8080

# TRUYEN GIA TRI LUC BUILD
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

ENTRYPOINT ["java", "-jar", "app.jar"]