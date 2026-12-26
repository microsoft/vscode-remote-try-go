ARG GO_VERSION=1.27.5
FROM golang:${GO_VERSION}-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50 AS go-toolchain
FROM mcr.microsoft.com/devcontainers/go:2-1.27-trixie@sha256:74f45fc4c2abe0de9a9acdb4225ffb3e58e6b28f9af2e209afaa8920a3d3b623

ARG GO_VERSION
RUN rm -rf /usr/local/go /go/bin
COPY --from=go-toolchain /usr/local/go /usr/local/go
RUN actual_version="$(GOTOOLCHAIN=local /usr/local/go/bin/go env GOVERSION)" \
    && if [ "${actual_version}" != "go${GO_VERSION}" ]; then \
        echo "Go image digest provides ${actual_version}; expected go${GO_VERSION}. Update GO_VERSION and the digest together." >&2; \
        exit 1; \
    fi

ENV GOROOT=/usr/local/go \
    GOPATH=/go \
    GOLANG_VERSION=${GO_VERSION} \
    GOTOOLCHAIN=local \
    PATH=/usr/local/go/bin:/go/bin:${PATH}

RUN export GOBIN=/go/bin GOPATH=/tmp/gotools GOCACHE=/tmp/gotools/cache \
    && mkdir -p /go/bin /tmp/gotools \
    && go install golang.org/x/tools/gopls@v0.25.0 \
    && go install honnef.co/go/tools/cmd/staticcheck@v0.8.2 \
    && go install golang.org/x/lint/golint@v0.0.0-20241112194109-818c5a804067 \
    && go install github.com/mgechev/revive@v1.18.0 \
    && go install github.com/go-delve/delve/cmd/dlv@v1.28.0 \
    && go install github.com/fatih/gomodifytags@v1.17.0 \
    && go install github.com/haya14busa/goplay/cmd/goplay@v1.0.0 \
    && go install github.com/cweill/gotests/gotests@v1.10.0 \
    && go install github.com/josharian/impl@v1.5.0 \
    && go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.16.0 \
    && rm -rf /tmp/gotools \
    && chown -R vscode:golang /go \
    && chmod -R g+r+w /go \
    && find /go -type d -exec chmod g+s {} +
