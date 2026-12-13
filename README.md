# Vote image smoke test

This branch adds one PR check for the `vote` service: `.github/workflows/vote-smoke-test.yml`.

Baseline I started from: `63e9150ca17af4ed05880d4245e486481f73fcb4`

## What it checks

A `docker build` passing doesn't tell you much. The image can build fine and still crash the moment it starts. So the check actually runs the image and talks to it.

On every PR it:

- checks out the PR code and builds `vote/Dockerfile` with `vote/` as the context. I don't pass `--target`, so it builds the last stage (`final`), which is the gunicorn image that would really ship
- starts a container from that image and maps port 80 to `127.0.0.1:8080`
- curls `/` until it gets a 200, up to 30 tries with 2 s between them (5 s timeout per request)
- fails straight away if the container dies, and fails if none of the tries return 200. A refused connection shows up as `000`, so it can't sneak through as a pass
- prints `docker logs` if anything failed, then removes the container either way

Green = the image builds, starts and serves the vote page.
Red = look at which step failed. Build step means the image didn't build. "Container logs" tells you why it crashed or didn't answer.

I didn't need Redis for this. In `app.py` Redis is only used when someone POSTs a vote, so a plain `GET /` works with the container on its own.

## Permissions / safety

The workflow only gets `contents: read` and uses `pull_request`, not `pull_request_target`. No secrets, nothing gets pushed anywhere, the image only lives on the runner.

The repo already has `Build Vote`, `Build Result` and `Build Worker` workflows. They try to log in to Docker Hub and GHCR and push images, which needs secrets my fork doesn't have. I turned them off in the fork's Actions settings instead of touching their files, so the PR only shows this check.

## Running it again

In CI: push to the PR, or hit "Re-run jobs" on the run.

Locally it's the same thing by hand:

```bash
docker build -t vote-smoke -f vote/Dockerfile vote
docker run -d --name vote-smoke -p 127.0.0.1:8080:80 vote-smoke
for i in $(seq 1 30); do
  s=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://127.0.0.1:8080/ || true)
  echo "try $i: $s"; [ "$s" = 200 ] && break; sleep 2
done
docker logs vote-smoke; docker rm -f vote-smoke
```

## Tested on

- PR head: `6bbae98d1b82280f294a5b50d998b8962f4c8473`
- merge commit tested: `9f84023ccfc27f75002103fa50371acac65b3fd4`
- ubuntu-24.04 runner, Docker `28.0.4`, Buildx `v0.39.1`
- PR: https://github.com/dhruvilsatani/example-voting-app/pull/1
- green run: https://github.com/dhruvilsatani/example-voting-app/actions/runs/49160402359

## Notes from getting it working

I went with a retry loop instead of `docker run` + a fixed `sleep`. A fixed sleep is a guess either way. Too short and the check fails randomly while gunicorn is still booting its workers, too long and every run wastes time. Retrying until a 200 (with a hard limit) is quicker when things are fine and still ends when they're not.

To check that the check actually catches a broken image, I changed the gunicorn entrypoint in `vote/Dockerfile` from `app:app` to `app:missing` and pushed it to the PR. The image still built without problems, but the container exited right after starting, so the check went red with `container exited before serving requests` and the "Container logs" step printed gunicorn's error. That points at container startup, not the app code or the check itself. I reverted it in the next commit and the check went green again.
Red run: https://github.com/dhruvilsatani/example-voting-app/actions/runs/49160277358

The first runs also showed a warning that `actions/checkout@v4` targets Node.js 20, which GitHub is deprecating, so I bumped it to `actions/checkout@v5`.

## Limitation

It only proves the page loads. Voting (POST + Redis), the worker, db and result service aren't tested at all. Also the base image comes in by tag (`python:3.11-slim`), so if that image changes upstream the result could change without any change in this repo.

## If I had more time

- a compose-based test that also submits a vote
- an image scan (Trivy or similar) as its own job
- pin the base image by digest
- build caching so runs are faster
- maybe a `paths:` filter for `vote/**`, but I left it out on purpose. If this becomes a required check, a skipped run can block merging
