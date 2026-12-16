FROM ghcr.io/openclaw/openclaw:latest  
  
USER root  

# 1) 系统工具 + 浏览器运行依赖 + chromium + 常用字体  
RUN apt-get update && apt-get install -y --no-install-recommends \  
    sqlite3 \  
    vim \  
    curl \  
    sqlite3 \  
    rclone \  
    ca-certificates \  
    chromium \  
    libnss3 libnspr4 \  
    libatk1.0-0 libatk-bridge2.0-0 \  
    libcups2 \  
    libdrm2 \  
    libxkbcommon0 \  
    libxcomposite1 libxdamage1 libxext6 libxfixes3 libxrandr2 \  
    libgbm1 \  
    libpango-1.0-0 libcairo2 \  
    libasound2 \  
    fonts-noto-cjk fonts-noto-color-emoji \  
 && rm -rf /var/lib/apt/lists/*  
  
# 2) 固定 Playwright 版本，并把浏览器缓存写入镜像层  
ARG PLAYWRIGHT_VERSION=1.50.1  
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright  
ENV CHROME_PATH=/usr/bin/chromium  
  
WORKDIR /app  
  
# 如果 /app 没有 package.json，补一个最小的  
RUN test -f package.json || (printf '{\n  "name": "openclaw-app",\n  "private": true\n}\n' > package.json)  
  
# 3) 关键：不用 npm 安装 Playwright（会触发 npm 的奇怪报错），改用 pnpm  
# 4) 关键：/app 在这个镜像里被当成 workspace root，所以 pnpm add 需要加 -w  
RUN corepack enable \  
 && corepack prepare pnpm@9.15.3 --activate \  
 && pnpm add -Dw -w playwright@${PLAYWRIGHT_VERSION} \  
 && pnpm exec playwright install chromium \  
 && pnpm exec playwright install-deps chromium  
  
USER node 
