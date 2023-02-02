Welcome to the stark-build wiki!

This page contains information of impact on changes over every over versions
of Stark Build that may need user repository adaptations or compatibility
issues.

## 0.1.0 -> 0.1.1

No local changes needed



## (old unversioned) -> 0.1.0

### Docker

The following environment variables have been deprecated:

* DOCKER_BASE_IMAGE
* GCP_PROJECT

The following environment variables are to be used instead:

* DOCKER_IMAGE_PREFIX
* DOCKER_REMOTE

TODO : environment variables upgrade guide