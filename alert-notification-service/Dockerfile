FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/alert-notification-service-*.jar app.jar

EXPOSE 9095

ENTRYPOINT ["java","-jar","app.jar"]