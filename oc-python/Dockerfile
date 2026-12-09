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

ENV TZ=UTC

RUN apk add --no-cache curl jq bash fd ripgrep ca-certificates tzdata fontconfig

COPY --from=build /root/.opencode/bin/opencode /usr/local/bin/opencode

COPY AGENTS.md opencode.json ./
COPY opencodex /usr/local/bin/opencodex

RUN chmod +x /usr/local/bin/opencodex

FROM runtime

LABEL org.opencontainers.image.title="opencode-python"
LABEL org.opencontainers.image.description="Python 3.13 image for opencode agents"

RUN apk add --no-cache python-3.13-base py3.13-pip-base

COPY oc-python/README.md README.md
COPY oc-python/.agents .agents

RUN ln -sf /usr/bin/python3.13 /usr/bin/python \
    && ln -sf /usr/bin/pip3.13 /usr/bin/pip

ENV TZ=UTC \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    ZSTDEXE_MEMFD=0 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

ENTRYPOINT ["opencode"]
