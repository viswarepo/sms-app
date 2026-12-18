FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/plan-catelog-service-*.jar app.jar

EXPOSE 9088

ENTRYPOINT ["java","-jar","app.jar"]