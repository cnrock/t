FROM --platform=$TARGETPLATFORM ubuntu:22.04

LABEL maintainer="Wan Jie <webmaster@wanjie.info>"

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai \
    NODE_ENV=production

# 设置时区
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 1. 安装所有必要的系统依赖（以root用户运行，不需要sudo）
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    wget \
    gnupg \
    lsb-release \
    sudo \
    git \
    build-essential \
    python3 \
    && rm -rf /var/lib/apt/lists/*

# 2. 安装 Node.js 22（molt.bot需要）
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# 3. 安装 pnpm（使用npm安装，避免corepack可能的问题）
RUN npm install -g pnpm && npm cache clean --force

# 4. 创建非root用户，但先不切换
WORKDIR /app
RUN useradd -m -u 1001 -s /bin/bash appuser && \
    chown -R appuser:appuser /app

# 5. 以root身份运行安装脚本（避免sudo问题）
# 设置一个假的sudo命令，让安装脚本可以继续
RUN ln -sf /bin/true /usr/bin/sudo

# 6. 下载并分析安装脚本，手动执行必要步骤
# 首先查看安装脚本内容
RUN curl -fsSL https://molt.bot/install.sh -o /tmp/install.sh && \
    chmod +x /tmp/install.sh

# 7. 创建一个修改后的安装脚本，移除sudo调用
RUN cat /tmp/install.sh | \
    sed 's/sudo apt-get install/apt-get install -y/g' | \
    sed 's/sudo //g' | \
    sed 's/curl -fsSL https:\/\/molt.bot\/install.sh | bash/# already installing/g' > /tmp/install-modified.sh && \
    chmod +x /tmp/install-modified.sh

# 8. 以root用户运行修改后的安装脚本
RUN cd /tmp && bash /tmp/install-modified.sh

# 9. 切换到非root用户
USER appuser

# 10. 设置环境变量
ENV PATH="/home/appuser/.local/bin:/home/appuser/.bun/bin:$PATH"

# 11. 确保molt.bot安装在用户目录下
RUN mkdir -p /home/appuser/.molt-bot && \
    chown -R appuser:appuser /home/appuser/.molt-bot

WORKDIR /home/appuser/.molt-bot

# 12. 暴露端口
EXPOSE 3000

# 13. 启动命令（根据实际安装调整）
CMD ["node", "index.js"]
