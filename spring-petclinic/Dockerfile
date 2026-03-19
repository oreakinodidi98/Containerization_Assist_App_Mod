# syntax=docker/dockerfile:1
# Multi-stage Dockerfile for Spring PetClinic
# Base image: Eclipse Temurin 21 on Alpine for Java Spring Boot applications

# Stage 1: Build stage using Maven
FROM eclipse-temurin:21-jdk-alpine AS builder

# Install Maven (since we're not using a Maven base image)
RUN apk add --no-cache maven

# Set working directory
WORKDIR /app

# Copy Maven wrapper files and pom.xml first for better layer caching
COPY mvnw mvnw.cmd ./
COPY .mvn .mvn
COPY pom.xml ./

# Copy source code
COPY src ./src

# Build the application (dependencies will be downloaded during build)
RUN mvn clean package -DskipTests -B

# Stage 2: Runtime stage with minimal JRE
FROM eclipse-temurin:21-jre-alpine

# Install curl for health checks
RUN apk add --no-cache curl

# Create non-root user for running the application
RUN addgroup -g 1001 -S appuser && \
    adduser -u 1001 -S appuser -G appuser

# Set working directory
WORKDIR /app

# Copy the built artifact from builder stage
COPY --from=builder --chown=appuser:appuser /app/target/*.jar app.jar

# Switch to non-root user
USER appuser

# Expose application port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

# Set JVM options for container environment
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError"

# Run the application
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
