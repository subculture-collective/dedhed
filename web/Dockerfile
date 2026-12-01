FROM node:24-bookworm-slim AS build
WORKDIR /src
RUN npm install --global pnpm@10.33.0 --force
COPY package.json pnpm-lock.yaml .npmrc ./
RUN pnpm install --frozen-lockfile
COPY . ./
ARG VITE_DEDHED_AUDIENCE=private
ENV VITE_DEDHED_AUDIENCE=$VITE_DEDHED_AUDIENCE
RUN pnpm build
FROM nginx:1.31.10-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae
COPY --from=build /src/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
