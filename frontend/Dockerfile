# Next.js (Rode). Migrasi database TIDAK dijalankan saat build; atur lewat AUTO_MIGRATE bila perlu.
FROM node:24-slim
WORKDIR /app
RUN npm install -g yarn --force
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile --network-timeout 120000
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN yarn build
ENV NODE_ENV=production
EXPOSE 3000
USER node
CMD ["yarn", "serve", "-H", "0.0.0.0", "-p", "3000"]
