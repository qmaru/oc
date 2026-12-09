FROM golang:alpine AS go

RUN CGO_ENABLED=0 go install github.com/qmaru/zstdexe@latest

FROM cgr.dev/chainguard/wolfi-base AS build

COPY --from=go /go/bin/zstdexe /usr/local/bin/zstdexe

RUN apk add --no-cache curl bash

# opencode core
RUN curl -fsSL https://opencode.ai/v2/install | bash \
    && zstdexe /root/.opencode/bin/opencode

FROM cgr.dev/chainguard/wolfi-base AS runtime

WORKDIR /workspace

ENV TZ=UTC \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    ZSTDEXE_MEMFD=0

RUN apk add --no-cache curl jq bash fd ripgrep ca-certificates tzdata fontconfig

COPY --from=build /root/.opencode/bin/opencode /usr/local/bin/opencode

COPY AGENTS.md opencode.json ./
COPY opencodex /usr/local/bin/opencodex

RUN chmod +x /usr/local/bin/opencodex

FROM runtime

LABEL org.opencontainers.image.title="opencode-base"
LABEL org.opencontainers.image.description="Busybox image for opencode agents"

COPY oc-base/README.md README.md
COPY oc-base/.agents .agents

ENTRYPOINT ["opencode"]
