# Ephemeral File Server (TypeScript + Effect)

A highly optimized Node.js service created to securely store and serve images exactly once. Built strictly with the functional programming ecosystem [Effect](https://effect.website/) for robust type-safety and error-handling without relying on any `any` types.

Required Node.js version is **v22.x** and relies on Yarn for package management.

## Features

- **Store an image:** Accepts a POST request with `multipart/form-data` and saves it strictly to local temporary storage.
- **View exactly once:** Fetches an image via a GET endpoint, strictly verifies existence, returns the payload to the requester, and synchronously unlinks it from disk.
- **Strict Typing:** Completely built relying on `@effect/platform` types without `any` bypasses.

## Quick start (Docker, no clone needed)

A prebuilt image (`linux/amd64` and `linux/arm64`) is published to the GitHub
Container Registry on every push to `master`:

```bash
docker run -d --name ephemeral-file-server --restart unless-stopped \
  -p 3000:3000 \
  -e BASE_URL=http://<your-host>:3000 \
  -v "$PWD/uploads:/app/uploads" \
  ghcr.io/anb98/ephemeral-file-server:latest
```

Or with Compose — download only `docker-compose.yml` (the deployment file;
ignore `docker-compose.override.yml`, which is for development), optionally add
a `.env` next to it, and start it:

```bash
mkdir ephemeral-file-server && cd ephemeral-file-server
curl -fsSLO https://raw.githubusercontent.com/Anb98/ephemeral-file-server/master/docker-compose.yml

# Optional overrides (defaults shown)
cat > .env <<'EOF'
HOST_PORT=3000
BASE_URL=http://localhost:3000
FILE_TTL_HOURS=24
EOF

docker compose up -d
```

`BASE_URL` is the public address used to build the links returned by
`POST /upload`, so set it to however clients reach this host. Pending uploads
are stored in `./uploads` next to the compose file, so they survive restarts
and image updates until they are read or expire.

To update to the latest image:

```bash
docker compose pull && docker compose up -d
```

## Development setup

1. **Clone the repository**

2. **Set up `.env` file**
   Copy the provided `.env.example` block to `.env` representing your environment variables:

   ```env
   PORT=3000
   HOST=0.0.0.0
   BASE_URL=http://localhost:3000
   UPLOAD_DIR=/tmp/ephemeral-uploads
   FILE_TTL_HOURS=24
   ```

3. **Install Dependencies**
   ```bash
   yarn install
   ```

## Running Locally

To start a local hot-reload development server:

```bash
yarn dev
```

To run a production build:

```bash
yarn build
yarn start
```

## Docker image

The image is built from the multi-stage Alpine `Dockerfile` by the
[`Publish Docker image`](.github/workflows/docker-publish.yml) workflow and
pushed to `ghcr.io/anb98/ephemeral-file-server` with these tags:

| Trigger | Tags |
| --- | --- |
| Push to `master` | `latest`, `sha-<short-sha>` |
| Push of a `vX.Y.Z` git tag | `X.Y.Z`, `X.Y`, `sha-<short-sha>` |

Pin a `sha-…` or version tag instead of `latest` when you need reproducible
deployments. The workflow can also be run manually from the Actions tab.

To build and run the image locally from source, run Compose inside the repo
checkout. It auto-loads `docker-compose.override.yml`, which builds the local
`Dockerfile` instead of pulling the published image:

```bash
docker compose up --build -d
```

Or without Compose:

```bash
docker build -t ephemeral-file-server .
docker run -p 3000:3000 -d ephemeral-file-server
```

## API Usage

### `POST /upload`

To upload multiple images, the form field part must be exactly named `image`.

```bash
curl -X POST -F "image=@/path/to/my-picture.png" http://localhost:3000/upload
```

**Response:**

```json
{
  "url": "http://localhost:3000/image/d3b07384-d113-4c91-b3b3-1f14800e84b1"
}
```

### `GET /image/:id`

The endpoint retrieves the provided ID, infers its Mime/content type precisely through extension, returns the buffer stream to front-facing agents, and completely unlinks/wipes the local file storage payload dynamically to emulate ephemeral lifecycles.

```bash
curl -i http://localhost:3000/image/d3b07384-d113-4c91-b3b3-1f14800e84b1
```

If you request the same object again:

```http
HTTP/1.1 404 Not Found
```

## Expiry behavior

Every uploaded file has a single, global time-to-live controlled by
`FILE_TTL_HOURS` (default `24`, must be a positive number). A background sweep
runs hourly (or on the TTL interval, whichever is shorter) and removes any
file older than the TTL whether or not it was ever retrieved. The read
endpoint also enforces the TTL on every request, so an expired file is never
served even if the sweep hasn't run yet. There is no per-upload override, and
the upload response never discloses an expiration time. An expired file, an
already-read file, and an unknown id all return the identical `404 Not Found`.
