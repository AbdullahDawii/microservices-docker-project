# Stage 1: build the WAR from source
FROM maven:3.9.9-eclipse-temurin-21-jammy AS build_image
RUN git clone --depth 1 -b docker https://github.com/hkhcoder/vprofile-project.git
RUN cd vprofile-project && mvn -q install -DskipTests

# Stage 2: run it on Tomcat
FROM tomcat:10-jdk21
RUN rm -rf /usr/local/tomcat/webapps/*
COPY --from=build_image vprofile-project/target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
CMD ["catalina.sh", "run"]
