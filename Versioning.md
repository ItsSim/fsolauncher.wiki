## Versioning

This project uses a custom versioning scheme to differentiate between stable releases and pre-releases (alpha versions). The versioning follows the pattern:

**major.minor.patch-release_type.counter**

- `major`, `minor`, and `patch` follow the [Semantic Versioning](https://semver.org/) guidelines.
- `release_type` is either `prod` for stable releases or `alpha` for pre-release versions.
- `counter` is a unique, incrementing number for each release within the same version and release type.

For example:

- `1.8.14-prod.3` represents the third stable release of version `1.8.14`.
- `1.8.14-alpha.5` represents the fifth alpha (pre-release) of version `1.8.14`.

Using this versioning scheme helps to clearly distinguish between stable releases meant for production use and pre-releases meant for development and testing. It also ensures that each release within the same version and release type has a unique identifier.