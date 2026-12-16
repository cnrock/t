FROM --platform=$TARGETPLATFORM busybox:stable-glibc


ENV TIMEZONE="Asia/Shanghai"

# BusyBox 默认没有包管理器，需要手动安装或使用静态编译的二进制文件
RUN set -x && \
    # 安装 bash
    wget -O /bin/bash https://github.com/robxu9/bash-static/releases/download/5.2.015-1.2.3-2/bash-linux-x86_64 && \
    chmod +x /bin/bash && \
    # 安装 curl (使用静态编译版本)
    wget -O /bin/curl    https://github.com/moparisthebest/static-curl/releases/download/v8.11.0/curl-amd64 && \
    chmod +x /bin/curl && \
    # 安装其他必要工具
    # 注意：很多工具在 BusyBox 中已经有简化版本
    # 比如 wget -> busybox wget, ssh -> busybox ssh 等

# 设置时区（BusyBox 方式）
RUN ln -sf /usr/share/zoneinfo/${TIMEZONE} /etc/localtime && \
    echo "${TIMEZONE}" > /etc/timezone

# 验证安装的工具
RUN echo "Installed tools:" && \
    /bin/bash --version && \
    /bin/curl --version
