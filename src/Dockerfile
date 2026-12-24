FROM debian
EXPOSE 8080
RUN apt update && \
 apt install -y procps curl htop sl fastfetch && \
 curl -fsSL https://deb.nodesource.com/setup_26.x -o nodesource_setup.sh && \
 bash nodesource_setup.sh && \
 apt install -y nodejs
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 8080
ENTRYPOINT ["node", "server.js"]