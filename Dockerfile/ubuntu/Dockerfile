FROM ubuntu:latest
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        openssh-server \
        net-tools \
        pciutils \
        ibverbs-utils infiniband-diags   iproute2   net-tools perftest \
        vim openssl dnsutils && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
