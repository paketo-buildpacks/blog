---
title: Node.js 26 as the Default Node.js Version on Paketo Buildpacks
date: "2026-12-14T17:00:01+01:00"
slug: nodejs-26-on-paketo-buildpacks
author: pacostas
---

On 28 October 2026, **Node.js 26** moved to **Active Long Term Support (LTS)**. The Node.js project publishes those dates on its [release schedule](https://nodejs.org/en/about/previous-releases).

Node.js 26 is now the default runtime for the [Paketo Node.js buildpacks](https://github.com/paketo-buildpacks/nodejs) Unless you pin another version, the build installs Node.js 26 and the application image runs on Node.js 26.

To use an older Node.js version, pin it in one of the following places:

- `engines.node` in `package.json`
- a `.nvmrc` or `.node-version` file at the application root
- the `BP_NODE_VERSION` environment variable at build time, for example `--env BP_NODE_VERSION="24.*.*"`

## Process and effort

Setting Node.js 26 as the default required testing it across all Node.js buildpacks. That work showed that official Linux binaries need `libatomic` at runtime from Node.js 25 onward. Paketo added `libatomic` to the Ubuntu builder base images. See the Node.js notes on [official binary platforms and toolchains](https://github.com/nodejs/node/blob/v26.x/BUILDING.md#official-binary-platforms-and-toolchains).

## Builders

Node.js 26 is the default on the maintained Paketo builders.

You can build on **Ubuntu**

- [`paketobuildpacks/ubuntu-resolute-builder`](https://github.com/paketo-buildpacks/ubuntu-resolute-builder)
- [`paketobuildpacks/ubuntu-noble-builder`](https://github.com/paketo-buildpacks/ubuntu-noble-builder)
- [`paketobuildpacks/builder-jammy-base`](https://github.com/paketo-buildpacks/builder-jammy-base)

or **Red Hat Universal Base Image (UBI)**

- [`docker.io/paketobuildpacks/ubi-10-builder`](https://github.com/paketo-buildpacks/ubi-10-builder)
- [`docker.io/paketobuildpacks/ubi-9-builder`](https://github.com/paketo-buildpacks/ubi-9-builder)
- [`docker.io/paketobuildpacks/builder-ubi8-base`](https://github.com/paketo-buildpacks/builder-ubi8-base)

## Try a sample application

### Prerequisites

- [Pack CLI](https://buildpacks.io/docs/for-platform-operators/how-to/integrate-ci/pack/#install)
- [Docker](https://docs.docker.com/engine/install/) or [Podman](https://podman.io/docs/installation). _If you use Podman, follow the [build-on-Podman instructions](https://buildpacks.io/docs/for-app-developers/how-to/special-cases/build-on-podman/)._

1. Clone the Paketo samples repository if you do not already have a Node.js application:

```
git clone https://github.com/paketo-buildpacks/samples
```

2. Build the application:

```sh
pack build nodejs-app \
    --path samples/nodejs/npm \
    --builder paketobuildpacks/ubuntu-noble-builder
```

3. Confirm the new Node.js version appears on the logs

```text
Selected Node Engine version (using ): 26.15.0
```

4. Run the image:

```sh
docker run -d --rm --name nodejs-app-container -p 8080:8080 nodejs-app
```

5. Confirm the application is up and running

```sh
curl http://localhost:8080
```

6. Stop the container:

```sh
docker stop nodejs-app-container
```

To learn on how to reduce the final app image size, see the [Containerizing and Optimizing Node.js Applications with Paketo Buildpacks](https://blog.paketo.io/posts/containerizing-nodejs-apps/).

## Contributing

If you would like to **contribute to** the Node.js Buildpacks or the Paketo implementation of Cloud Native Computing Foundation (CNCF) buildpacks in general, feel free to take a look at the community instructions on how to [get involved](https://github.com/paketo-buildpacks/community?tab=readme-ov-file#how-to-get-involved) or check out [this blog post on the topic](https://blog.paketo.io/posts/paketo-buildpacks-contributors-wanted/).

Happy building!
