# Hyperf Metric

🔭 Drop-in replacement for the `hyperf/metric` component.

Suited for special needs, especially for OpenTelemetry, New Relic and Dynatrace platforms.

Compatible with Hyperf 3.1 and 3.2. Hyperf 3.2 requires PHP 8.2 or newer.
The project uses the individual Hyperf components instead of requiring
`hyperf/utils`, which has no stable 3.2 release.

## Getting started

### Install

#### Add OpenCodeCo's Composer repository:
```shell
composer config repositories.opencodeco composer https://composer.opencodeco.dev
```

#### Update your `hyperf/metric`:
```shell
composer update hyperf/metric
```
