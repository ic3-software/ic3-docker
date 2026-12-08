FROM azul/zulu-openjdk-alpine:25.0.5.1-25.38

ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

# Chromium (printing).

RUN set -eux \
    && apk upgrade --no-cache \
    && apk add --no-cache \
        chromium \
        tini \
# eMudhra (emSign) roots distrusted : remove them from the OS trust store.
    && rm -f /usr/share/ca-certificates/mozilla/emSign* \
    && update-ca-certificates

ARG ICCUBE_KIT_URL

# icCube
# Pass the actual URL (i.e., ICCUBE_KIT_URL) to the build command (e.g., http://192.168.1.22:8080/icCube-8.2.2.zip)

RUN set -eux \
    && apk --no-cache add curl \
    && apk --no-cache add unzip \
    && mkdir -p /opt/icCube \
    && curl -fsSL "$ICCUBE_KIT_URL" --output icCube.zip \
    && unzip icCube.zip -d /opt/icCube \
    && rm icCube.zip \
    && apk del curl unzip \
# Make fileSystemRoot visible from icCube as a shared drive.
    && sed -i 's/fileSystemRoot value=""/fileSystemRoot value="\/home\/ic3\/data"/g' /opt/icCube/bin/icCube.xml \
    && sed -i 's/fileSystemRootVisibleInDocs value="false"/fileSystemRootVisibleInDocs value="true"/g' /opt/icCube/bin/icCube.xml  \
# Printing requires an enterprise license.
    && sed -i 's/printComponentConfiguration active="false"/printComponentConfiguration active="true"/g' /opt/icCube/bin/icCube.xml \
    && sed -i 's/<!--<exec>chromium<\/exec>-->/<exec>chromium-browser<\/exec>/g' /opt/icCube/bin/icCube.xml \
# Create the ic3 user (and its home directory).
    && addgroup -S ic3 && adduser -S ic3 -G ic3 \
    && mkdir -p /home/ic3/data && chown -R ic3:ic3 /home/ic3

# Printing: cdp4j safe_process : not required (otherwise amd64 only: Windows/Linux/MacOS).

ENV ICCUBE_NO_SAFE_PROCESS=1

# icCube listening HTTP port.

EXPOSE 8282

USER ic3

# tini as PID 1 : forwards the signals to the JVM and reaps orphaned Chromium processes.

ENTRYPOINT ["/sbin/tini", "--"]

CMD ["/opt/icCube/bin/icCube.sh"]
