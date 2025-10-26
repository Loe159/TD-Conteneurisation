FROM node
ADD package.json /app/package.json

WORKDIR /app
RUN npm install

ADD src /app/src

cmd ["npm", "start"]
