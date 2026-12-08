---
title: "About Usher: the authors and the project history"
description: "Usher is built by Piotr Krzysztof Lis and Jakub Kucharski. A revived university project, deployed as a live football ticket reservation demo with no payments."
---

# About

Usher began as a university project. Revived and deployed as a working demo.
It does not include payment processing or other real-world functionality.

## What is in the repository

The repository holds everything the demo runs on:

- the Go REST API, in the repository root (see the [API](api.md) page);
- the React app and the Cloudflare Worker that serves it, in `frontend/` (see [Architecture](architecture.md));
- the Kubernetes manifests that Argo CD deploys, in `k8s/`;
- these docs, in `website/`.

The first commit is from November 2024. The project is under the MIT licence. Run it yourself with [Getting started](getting-started.md), or pull the published [images](images.md).

## Authors

**Piotr Krzysztof Lis**

- [piotrkrzysztof.dev](https://piotrkrzysztof.dev)
- [LinkedIn](https://www.linkedin.com/in/straightchlorine/)
- [GitHub](https://github.com/straightchlorine)
- [Codeberg](https://codeberg.org/piotrkrzysztof)

**Jakub Kucharski**

- [LinkedIn](https://www.linkedin.com/in/jakub-kucharski-360811305/)
- [GitHub](https://github.com/kubson2002k)

## Links

- [Live demo](https://usher.piotrkrzysztof.dev)
- [Source repository](https://github.com/straightchlorine/usher)
- [Docker Hub](https://hub.docker.com/u/straightchlorine)
