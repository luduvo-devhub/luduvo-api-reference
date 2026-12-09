# Luduvo API Reference

Community-maintained, unofficial documentation for the Luduvo Web API.

- [Interactive reference](https://luduvo-devhub.github.io/luduvo-api-reference/)
- [OpenAPI 3.1 specification](docs/openapi.json)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

## Status

Version 2.0 rebuilds the reference from the contracts implemented by [luduvo.py](https://github.com/StarryDevelopment/luduvo.py). It is not an official or independently live-verified specification. Unknown fields, access requirements and rate limits are deliberately left unspecified.

The OpenAPI file is the canonical source. Earlier Markdown documentation is historical and may be outdated. Session credentials and OAuth access tokens are separate mechanisms.

## Development

Serve the docs directory locally:

```sh
python -m http.server 8000 --directory docs
```

Open http://localhost:8000. Scalar is loaded from a CDN; no API proxy is provided. Do not enter account credentials into the hosted documentation. Validate changes with:

```sh
python -m pip install openapi-spec-validator
openapi-spec-validator docs/openapi.json
```

This project is independent of Luduvo and Starry Development.
