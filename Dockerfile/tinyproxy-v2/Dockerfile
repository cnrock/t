#FROM alpine
FROM --platform=$TARGETPLATFORM  alpine:latest
LABEL maintainer="Stille <stille@ioiox.com>"
# update by cnrock @ 2024-07-11

ENV VERSION 1.11.2

RUN set -xe && \
    apk add tzdata && \
    cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && \
    echo "Asia/Shanghai" > /etc/timezone && \
    apk del tzdata

RUN set -xe \
    && apk add --no-cache tinyproxy 
COPY tinyproxy.conf /etc/tinyproxy/tinyproxy.conf

VOLUME /etc/tinyproxy
EXPOSE 8888

CMD ["tinyproxy", "-d"]
