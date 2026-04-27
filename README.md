# va-sample-golang

Minimal Go HTTP application used as a sample deployment target by the Valtunox
provisioner. Uses only the Go standard library (`net/http`) — no third-party
dependencies.

## Endpoints

| Method | Path      | Returns                          |
|--------|-----------|----------------------------------|
| GET    | `/`       | HTML landing page (`index.html`) |
| GET    | `/health` | JSON health payload              |

## Configuration

| Env var    | Default | Purpose                   |
|------------|---------|---------------------------|
| `app_port` | `8080`  | Port the server binds to  |

## Build and run

### Docker

```
docker build -t va-sample-golang .
docker run --rm -p 8080:8080 va-sample-golang
```

Then open http://localhost:8080.

### Local

```
go run .
```

## License

MIT — see [LICENSE](LICENSE).
