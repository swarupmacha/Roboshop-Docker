FROM node:20
WORKDIR /app 
#creates and move to directory
COPY package.json .
COPY *.js .
RUN npm install
ENV CATALOGUE_PORT="8080" \
    CATALOGUE_HOST="catalogue" \
    REDIS_HOST="redis"
CMD ["node","server.js"]