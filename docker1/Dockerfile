FROM golang:1.23

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY main.go parcel.go parcel_test.go ./
COPY tracker.db ./

# Упрощённая сборка (без кросс-компиляции)
RUN go build -o /tracker-app

CMD ["/tracker-app"]