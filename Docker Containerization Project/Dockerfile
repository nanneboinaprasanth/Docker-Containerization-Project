FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /workspace

# Install Maven in the builder image
RUN apk add --no-cache maven bash

# Cache Maven dependencies by copying pom.xml first
COPY app/pom.xml /workspace/
RUN mvn -f /workspace/pom.xml dependency:go-offline

# Copy application source code after dependencies are cached
COPY app/src /workspace/src

# Build the WAR (skip tests by default for faster builds; remove -DskipTests for CI)
RUN mvn -f /workspace/pom.xml clean package -DskipTests

FROM eclipse-temurin:17-jdk-alpine

ARG TOMCAT_VERSION=9.0.78
ENV CATALINA_HOME=/usr/local/tomcat

# Install curl and bash, download and extract Tomcat, create tomcat user
RUN apk add --no-cache curl bash tar && \
		mkdir -p ${CATALINA_HOME} && \
		curl -fSL "https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz" -o /tmp/tomcat.tar.gz && \
		tar -xzf /tmp/tomcat.tar.gz -C ${CATALINA_HOME} --strip-components=1 && \
		rm /tmp/tomcat.tar.gz && \
		rm -rf ${CATALINA_HOME}/bin/*.bat ${CATALINA_HOME}/webapps/ROOT && \
		addgroup -S tomcat && adduser -S -G tomcat tomcat && \
		chown -R tomcat:tomcat ${CATALINA_HOME}

# Copy the built WAR into Tomcat's webapps, renaming it to ROOT.war so it serves at the root context
COPY --from=builder /workspace/target/*.war ${CATALINA_HOME}/webapps/ROOT.war

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
	CMD curl -f http://localhost:8080/ || exit 1

USER tomcat

CMD ["sh", "/usr/local/tomcat/bin/catalina.sh", "run"]
