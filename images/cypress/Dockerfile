# Self-hosted GitHub Actions runner (Government of Alberta) capable of running
# Cypress end-to-end tests. Migrated from the adsp-apps-build in-cluster
# BuildConfig (github-runner-cypress) so it's built + published to GHCR alongside
# the other runner variants instead of built in-cluster.
#
# Cypress itself and Node are installed per job (actions/setup-node +
# cypress-io/github-action); this image only adds the browser system libraries.
FROM quay.io/redhat-github-actions/runner:latest

USER root
RUN dnf install -y xorg-x11-server-Xvfb gtk3-devel nss alsa-lib
USER $UID
