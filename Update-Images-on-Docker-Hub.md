The Docker images referenced in the installation instructions for this web application can be found under AlbertaSat's Docker Hub account. Navigate to the [Docker Hub website](https://hub.docker.com) and login using AlbertaSat's Docker Hub credentials below. The images hosted under this account are publicly accessible and the login info is only required if you plan on uploading a new docker image or an updated version of an existing docker image.

- username: `albertasatdocker`
- password: please reach out to the lead of the admin team to request access to this 

## When should updated images be pushed?
Whenever updates are pushed to the master branch of this repository, the related images (`ground-station-website:dev-latest` and `ground-station-website:user-latest`) should be rebuilt and updated so that they contain the most up-to-date version of the repository and its dependencies.

## How can an image be pushed to albertasatdocker's Docker Hub account?
In order to push an image (whether new or an updated version of an existing one), log in to the albertadocker account on Docker Desktop on your computer. Next, use the following command to push the image:

```bash

```

_Note this process could potentially be automated at a future date..._