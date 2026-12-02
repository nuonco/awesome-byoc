# Deployment

How to run your own copy of the Awesome BYOC website. The site in `.website` is built with Astro from the files in `tools/`. It needs no database and no environment variables.

## Spring Winter

[Spring Winter](https://springwinter.dev/) deploys the site into your own AWS account, as a container on AWS Fargate behind an HTTPS address.

### Before you start

- Fork this repository.
- Connect your [AWS account](https://docs.springwinter.dev/connect-aws) and [GitHub account](https://docs.springwinter.dev/connect-github) to Spring Winter.

### 1. Add a Dockerfile

Commit this as `Dockerfile` in the root of your fork, on the default branch:

```dockerfile
FROM node:22-bookworm-slim AS build
WORKDIR /app
COPY . .
RUN cd .website && npm install && npm run build

FROM caddy:2-alpine
COPY --from=build /app/.website/dist /srv
EXPOSE 8080
CMD ["caddy", "file-server", "--root", "/srv", "--listen", ":8080"]
```

The build context must be the repository root, because the site reads `tools/` from outside `.website`.

### 2. Create a web server

In a Spring Winter project, add a **Web server** from your fork with these settings:

| Setting | Value |
| --- | --- |
| Dockerfile path | `Dockerfile` |
| Root directory | `.` |
| Port | `8080` |
| Health path | `/` |
| CPU / memory | 0.25 vCPU / 0.5 GB |
| Copies | 1 |
| Environment variables | None |

Choose **Web server**, not **Static website**. Pages such as `/about` are built as `/about/index.html`, and the static website option returned 403 for them when tested.

### 3. Check the site

When the deployment succeeds, open the public URL, then open `/tools`, `/categories/databases` and `/about` directly. All of them should load.

### Make it your own

- Set `site` in `.website/astro.config.mjs` to your URL. It is used for the social preview links.
- Remove the Plausible and Vercel Analytics scripts from `.website/src/layouts/Layout.astro`, or replace them with your own. The Plausible script is the one used by awesomebyoc.com.

### Cost

Spring Winter is free for open-source apps, and AWS bills your account directly. Spring Winter estimated about $36 per month for the settings above in `us-east-1` (December 2026), before traffic, logs and build minutes. Delete the web server and its project when you no longer need them.
