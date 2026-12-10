# slm-service-offering-example

Example of a service offering kept in its own Git repository, for [Eclipse SLM](https://github.com/eclipse-slm/slm).
The Service Management can create offerings from such a repository and creates one offering version per release tag.

- `fabos.yaml`: offering definition (name, category, deployment type, files)
- `docker-compose.yml`, `.env`, `env.list`: deployment files
- `grafana.png`: cover image

Tags: `1.0.0` to `1.3.0` are versions. `non-version-tag` and `non-version-tag2` do not match the tag pattern of the
repository on purpose: the Service Management ignores such tags (`ServiceOfferingGitUpdater`), and its tests use this
repository to check it.

Moved from `FabOS-AI/fabos-slm-so-test-repo` (history and tags kept).
