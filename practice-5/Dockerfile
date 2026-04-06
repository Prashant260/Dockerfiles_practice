FROM node:latest

WORKDIR  /app

COPY package*.json .

RUN npm install

COPY . .

RUN npm run test

CMD ["node", "app.js" ]
