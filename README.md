# Hyrax

This is our Hyrax fork for tweaks to Bibra.

- [Branches](#branches)
- [Building](#building)

## Branches

- 'main' is Samvera Hyrax's main line.
- 'hyku-7.1.2-stable' is Hyrax from the point that Hyku 7.1.2 (our current pinned version) was built from.


## Building
Mostly extrapolated from the [Hyrax docs](https://github.com/samvera/hyrax/wiki/Create-New-Application-Based-On-Hyrax-Docker-Image), but we aren't publishing to ghcr yet.

```
export HYRAX_VERSION=v5.2.0 # or desired version
git checkout hyrax-$HYRAX_VERSION

docker build --target hyrax-base --tag ghcr.io/ubuffalo-dct/hyrax/hyrax-base:$(git rev-parse HEAD) .

docker tag ghcr.io/ubuffalo-dct/hyrax/hyrax-base:$(git rev-parse HEAD) ghcr.io/ubuffalo-dct/hyrax/hyrax-base:$HYRAX_VERSION

docker save ghcr.io/ubuffalo-dct/hyrax/hyrax-base:$HYRAX_VERSION | gzip > hyrax-base.$HYRAX_VERSION.tar.gz
docker load < hyrax-base.$HYRAX_VERSION.tar.gz
```
