When creating a Docker image to be used as the basis of a script in a guide, bear in mind the following:

* the container will be run with `--user 0:0`. This is so that root-only tasks can be performed as part of the `entrypoint`, and then execution drop down to a non-root user. Your `entrypoint` might handle the case where a container is started with `--user != 0:0`, but that is optional
* establish a `USER` in the `Dockerfile`. This way, when upload steps run the ownership of the file will be per that user. If `USER` is not set, then any uploaded files will be owned by root
* your image's `entrypoint` should handle any environment variables you expect by virtue of them being declared explicitly in the guide, or by virtue of them being the result of any presteps
