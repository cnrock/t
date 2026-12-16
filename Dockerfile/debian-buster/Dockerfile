FROM debian:buster-slim
LABEL MAINTAINER="webmaster@wanjie.info"
# 设置好系统时区为东八区以及中文字体支持
RUN apt-get clean && apt-get update \
    && apt-get install -y apt-utils
RUN apt-get install -y --no-install-recommends tzdata \
    && apt-get install -y --no-install-recommends openssl \
    && apt-get install -y --no-install-recommends ca-certificates \
    && apt-get install -y ttf-wqy-microhei locales curl bash \
    && sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
    && sed -i -e 's/# zh_CN.UTF-8 UTF-8/zh_CN.UTF-8 UTF-8/' /etc/locale.gen \
    && echo 'LANG="zh_CN.UTF-8"' > /etc/default/locale \
    && dpkg-reconfigure --frontend=noninteractive locales  \
    && update-locale LANG=zh_CN.UTF-8  \
    && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
# utf-8
ENV LANG zh_CN.UTF-8                         
ENV LANGUAGE zh_CN.UTF-8                   
ENV LC_ALL zh_CN.UTF-8    
# copy Dockerfile
COPY Dockerfile /root/Dockerfile
