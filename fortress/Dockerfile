FROM tomcat:8.5-jdk8-temurin

COPY artifacts/fortress-web.war /usr/local/tomcat/webapps/fortress-web.war
COPY artifacts/fortress-rest-2.0.3.war /usr/local/tomcat/webapps/fortress-rest-2.0.3.war

COPY artifacts/fortress-libs/*.jar /usr/local/tomcat/lib/

COPY fortress/fortress.properties /usr/local/tomcat/conf/fortress.properties
COPY fortress/fortress.properties /usr/local/tomcat/lib/fortress.properties
COPY fortress/fortress.properties /root/fortress.properties

EXPOSE 8080

CMD ["catalina.sh", "run"]
