FROM node:24.24.0-trixie-slim

ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
ENV GITLAB_CI=true

# Mirrors the base stage of the monorepo's Dockerfile.vr so local VR snapshots match CI.
# fonts-dejavu-* are what the full `node` image adds over -slim; git is for the Manual VR jobs.
RUN apt-get update \
  && apt-get upgrade -y \
  && apt-get install -y --no-install-recommends ca-certificates git fonts-dejavu-core fonts-dejavu-mono \
  && rm -rf /var/lib/apt/lists/*

RUN npm install -g corepack@latest && corepack enable && rm -rf /root/.npm

RUN pnpm dlx playwright@1.66.1 install --with-deps chromium firefox \
  && rm -rf /var/lib/apt/lists/* /root/.cache/pnpm /root/.local/share/pnpm

WORKDIR /app

CMD ["tail", "-f", "/dev/null"]
