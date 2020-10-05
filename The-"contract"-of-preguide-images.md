When creating a Docker image to be used as the basis of a script in a guide, bear in mind the following:

* the container will be run with `--user 0:0`. This is so that root-only tasks can be performed as part of the `entrypoint`, and then execution drop down to a non-root user
* establish a `USER` in the `Dockerfile`. This way, when upload steps run the ownership of the file will be per that user. If `USER` is not set, then any uploaded files will be owned by root
