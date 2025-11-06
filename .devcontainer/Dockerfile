FROM mcr.microsoft.com/vscode/devcontainers/typescript-node

ARG VERSION_CODENAME=trixie

RUN set -eux; \
  apt-get update; \
  DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    ca-certificates curl gnupg lsb-release; \
  rm -rf /var/lib/apt/lists/*; \
  curl -fsSL "https://www.mongodb.org/static/pgp/server-7.0.asc" \
    | gpg --dearmor -o /usr/share/keyrings/mongodb-archive-keyring.gpg; \
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/mongodb-archive-keyring.gpg] http://repo.mongodb.org/apt/debian bookworm/mongodb-org/7.0 main" \
    > /etc/apt/sources.list.d/mongodb-org-7.0.list; \
  printf "Package: *\nPin: release n=trixie\nPin-Priority: 900\n\nPackage: mongodb-*\nPin: release n=bookworm\nPin-Priority: 1001\n" \
    > /etc/apt/preferences.d/mongodb; \
  apt-get update; \
  DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    mongodb-mongosh mongodb-database-tools; \
  apt-get clean; \
  rm -rf /var/lib/apt/lists/*

WORKDIR /workspaces

CMD ["sleep", "infinity"]