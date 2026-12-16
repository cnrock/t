FROM node:16.13.2 as builder
#FROM docker.m.daocloud.io/node:16.13.2 as builder

WORKDIR /app
COPY . /app

# package-lock.json is needed
#RUN npm config set registry https://registry.npmjs.org/
#RUN npm config set proxy http://tiny:proxy88888@d1.880008.xyz:7777
#RUN npm config set https-proxy http://tiny:proxy88888@d1.880008.xyz:7777
RUN npm ci


ENV VUE_APP_PUBLIC_BASE_PATH=.

RUN npm run build

FROM nginx:1.26.1-alpine
#FROM docker.m.daocloud.io/nginx:1.21.6-alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY --from=builder /app/nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
