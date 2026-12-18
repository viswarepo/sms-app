FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/billing-payment-service-*.jar app.jar

EXPOSE 9099

ENTRYPOINT ["java","-jar","app.jar"]