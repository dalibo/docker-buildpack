# [ghcr.io/dalibo/buildpack]

Dalibo maintains a family of *buildpack* container image
for development and CI environment
of PostgreSQL and PostgreSQL tool projects.

- [ghcr.io/dalibo/buildpack]: basic tooling
  - [ghcr.io/dalibo/buildpack-mig]: with tooling for Oracle, MySQL, MariaDB, etc.
  - [ghcr.io/dalibo/buildpack-pkg]: packaging for debian, redhat, etc.
  - [ghcr.io/dalibo/buildpack-python]: for python-based project
    - [ghcr.io/dalibo/buildpack-postgres]: includes three major versions of PostgreSQL server
      - [ghcr.io/dalibo/buildpack-postgres-dev]: for extension development
  - [ghcr.io/dalibo/buildpack-rust]: for rust-based project
    - [ghcr.io/dalibo/buildpack-rust-postgres]: includes all the major versions of PostgreSQL server
      
[ghcr.io/dalibo/buildpack]: https://github.com/dalibo/docker-buildpack
[ghcr.io/dalibo/buildpack-mig]: https://github.com/dalibo/docker-buildpack-mig
[ghcr.io/dalibo/buildpack-pkg]: https://github.com/dalibo/docker-buildpack-pkg
[ghcr.io/dalibo/buildpack-python]: https://github.com/dalibo/docker-buildpack-python
[ghcr.io/dalibo/buildpack-postgres]: https://github.com/dalibo/docker-buildpack-postgres
[ghcr.io/dalibo/buildpack-postgres-dev]: https://github.com/dalibo/docker-buildpack-postgres-dev
[ghcr.io/dalibo/buildpack-rust]: https://github.com/dalibo/docker-buildpack-rust
[ghcr.io/dalibo/buildpack-rust-postgres]: https://github.com/dalibo/docker-buildpack-rust-postgres

You are strongly encouraged to pin SHA256 when using an image!

## Contents

Buildpack image for development of PostgreSQL tooling:

- PGDG repositories.
- bzip2, zip, xz
- curl, wget, ca-certificates
- git
- [gh](https://github.com/cli/cli)
- jq
- make
- psql
- retry, wait-for-it.sh
- shellchecks
- ssh
- sudo
- tini
- a system user named `testuser`.
- `en_US.UTF-8` locale.

This image does not include GCC nor PostgreSQL server.

Each images does not includes all tools, to save disk space and bandwidth. If
you need a tool in a specific image, just ask.


## Debian specificities

Debian images are based on official buildpack-deps:*-curl. They includes the
following extra tools:

- bats

Also, Debian images does not includes Python.


## Tags

- `alpine`.
- `bookworm`.
- `centos6`.
- `centos7`.
- `jammy`.
- `noble`.
- `rockylinux8`
- `rockylinux9`
- `rockylinux10`
- `trixie`
- `resolute`


## retry

The retry script retries the given command 10 times, sleeping from 0 to 10
seconds.

``` console
root@ea6830e87421:/etabli# retry false bla bla
+ for s in {0..10}
+ false bla bla
+ sleep 0
+ for s in {0..10}
+ false bla bla
+ sleep 1
+ for s in {0..10}
+ false bla bla
+ sleep 2
...
```

## Contributing

Image usage by Dalibo projects is documented in [wiki](https://github.com/dalibo/docker-buildpack/wiki).
