# Use a full JDK image
FROM openjdk:21-jdk-slim

# Install necessary tools (for Maven wrapper)
RUN apt-get update && apt-get install -y dos2unix curl bash && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy the entire backend project
COPY . .

# Ensure the Maven wrapper is executable and uses Linux line endings
RUN dos2unix mvnw && chmod +x mvnw

# Build the project without tests
RUN ./mvnw clean package -DskipTests

# Expose backend port
EXPOSE 8081

# Run the built JAR file
ENTRYPOINT ["java", "-jar", "target/carrental-backend-0.0.1-SNAPSHOT.jar"]
