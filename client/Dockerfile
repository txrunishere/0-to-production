# first build the client and then serve it is a good practice

# build stage

FROM node:22-alpine AS build
# we name that as build for reference

WORKDIR /app

RUN npm i -g pnpm

COPY package*.json .
COPY pnpm-lock.yaml .

RUN pnpm i

COPY . .

RUN pnpm build


# production stage

FROM node:22-alpine

WORKDIR /app

RUN npm i -g serve

COPY --from=build ./app/dist ./

EXPOSE 3000

CMD [ "serve","-s", ".", "-l", "3000" ]
