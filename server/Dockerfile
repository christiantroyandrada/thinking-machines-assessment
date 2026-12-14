FROM node:22.24.0-alpine3.24@sha256:c61d3350ca158f233d0089b94230c2225bbad04cf25d7c7b9f7dd1a113ff8a75
WORKDIR /app
RUN apk upgrade --no-cache \
    && apk add --no-cache openssl ca-certificates 'zlib>=1.4-r0'
COPY package*.json ./
RUN npm ci --omit=dev
COPY prisma ./prisma
RUN ./node_modules/.bin/prisma generate \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
        /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
        /usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn-v1.22.22
COPY . .
EXPOSE 4000
CMD ["sh", "-c", "./node_modules/.bin/prisma db push && node prisma/seed.js && exec node src/index.js"]
