FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# El commit que arma esta imagen, embebido en el binario para que coincida
# con el release de Sentry que crea el pipeline (ver deploy-prod en ci.yml).
ARG GIT_SHA=""
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-X main.gitSHA=${GIT_SHA}" -o /api ./cmd/api

# ---- Etapa 2: tests (parte del build, con el SDK de Go adentro) ----
FROM builder AS test
ENTRYPOINT ["sh", "scripts/check-coverage.sh"]

# ---- Etapa 3: runtime ----
FROM alpine:3.20
LABEL org.opencontainers.image.source https://github.com/Max20050/ingsoft3
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /api .
EXPOSE 8080
CMD ["./api"]
