# Build stage: the full Go toolchain, discarded after the build.
# Images are pinned by digest as well as tag, so a re-pushed tag can't change what
# gets built. Dependabot proposes updates to both.
FROM golang:1.27.5-trixie@sha256:0927a69e8e51ee2a7c8a9eebd81faf0dc9b363f3192a7e84f8c9b41635565f3c AS build

WORKDIR /src
# Download modules in their own layer, so code changes don't re-download them
COPY go.mod go.sum ./
RUN go mod download && go mod verify

COPY . .
# Set by the release workflow; plain builds report "dev"
ARG VERSION=dev
# Static binary (no libc needed at runtime), no local paths baked in, no debug info.
# go-git is pure Go, so there's no git binary to ship either.
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" -o /out/api .

# Runtime stage: distroless "static" has no shell, package manager, or libc. Just CA
# certificates, timezone data, and a nonroot user (UID 65532).
FROM gcr.io/distroless/static-debian13:nonroot@sha256:25ac8f0c3b2334a9eb05452266bd4697864a8c8ef0ef71e5e6480d7f92868329

COPY --from=build /out/api /api
USER 65532:65532
# 8080: the API (for the web app). 9090: /healthz and /metrics (for the kubelet
# and Prometheus). The repository copies go in /data/repos, a volume.
EXPOSE 8080 9090
ENTRYPOINT ["/api"]
