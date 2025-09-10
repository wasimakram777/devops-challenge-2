FROM node:20-alpine
WORKDIR /app

RUN corepack enable
COPY packages/frontend/package.json /app/package.json
COPY packages/frontend/pnpm-lock.yaml /app/pnpm-lock.yaml
RUN pnpm install --frozen-lockfile

COPY packages/frontend/ /app/

ENV NUXT_PUBLIC_API_ENVIRONMENT=dev
EXPOSE 3000
CMD ["pnpm", "dev", "--host", "--port", "3000"]
