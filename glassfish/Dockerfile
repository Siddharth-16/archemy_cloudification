FROM eclipse-temurin:8-jdk

COPY glassfish/glassfish5 /opt/glassfish5
COPY artifacts/archemy.ear /opt/glassfish5/glassfish/domains/domain1/autodeploy/archemy.ear
COPY artifacts/mysql-connector-java-5.1.40-bin.jar /opt/glassfish5/glassfish/domains/domain1/lib/mysql-connector-java-5.1.40-bin.jar
COPY artifacts/fortress-libs/fortress-core-2.0.3.jar \
     /opt/glassfish5/glassfish/domains/domain1/lib/

RUN chmod +x /opt/glassfish5/bin/asadmin \
    && chmod +x /opt/glassfish5/bin/* \
    && find /opt/glassfish5/glassfish/bin -type f -exec chmod +x {} \; || true


EXPOSE 9999 4848

CMD ["/opt/glassfish5/bin/asadmin", "start-domain", "--verbose", "domain1"]