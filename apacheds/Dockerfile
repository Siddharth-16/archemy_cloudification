FROM eclipse-temurin:8-jre

ENV APACHEDS_VERSION=2.0.0.AM25
ENV APACHEDS_HOME=/opt/apacheds

RUN apt-get update && apt-get install -y wget tar netcat-openbsd ldap-utils && rm -rf /var/lib/apt/lists/*

WORKDIR /opt

RUN wget https://archive.apache.org/dist/directory/apacheds/dist/${APACHEDS_VERSION}/apacheds-${APACHEDS_VERSION}.tar.gz \
    && tar -xzf apacheds-${APACHEDS_VERSION}.tar.gz \
    && mv apacheds-${APACHEDS_VERSION} ${APACHEDS_HOME} \
    && rm apacheds-${APACHEDS_VERSION}.tar.gz

COPY bootstrap/apacheds-fortress.ldif /bootstrap/apacheds-fortress.ldif
COPY bootstrap/apacheds-example.ldif /bootstrap/apacheds-example.ldif

EXPOSE 10389

CMD ["/bin/bash", "-c", "\
  ${APACHEDS_HOME}/bin/apacheds.sh default start; \
  echo 'Waiting for ApacheDS...'; \
  until nc -z localhost 10389; do sleep 2; done; \
  echo 'ApacheDS started. Importing Fortress schema...'; \
  ldapadd -c -x -H ldap://localhost:10389 -D 'uid=admin,ou=system' -w secret -f /bootstrap/apacheds-fortress.ldif || true; \
  sleep 5; \
  echo 'Importing ArchNav/Fortress LDAP data - pass 1...'; \
  ldapadd -c -x -H ldap://localhost:10389 -D 'uid=admin,ou=system' -w secret -f /bootstrap/apacheds-example.ldif || true; \
  echo 'Importing ArchNav/Fortress LDAP data - pass 2...'; \
  ldapadd -c -x -H ldap://localhost:10389 -D 'uid=admin,ou=system' -w secret -f /bootstrap/apacheds-example.ldif || true; \
  echo 'Importing ArchNav/Fortress LDAP data - pass 3...'; \
  ldapadd -c -x -H ldap://localhost:10389 -D 'uid=admin,ou=system' -w secret -f /bootstrap/apacheds-example.ldif || true; \
  echo 'ApacheDS bootstrap complete.'; \
  tail -f ${APACHEDS_HOME}/instances/default/log/apacheds.log \
"]