# Self-hosted GitHub Actions runner (Government of Alberta) capable of running
# Playwright end-to-end tests. Layers Chromium's runtime shared libraries onto the
# redhat-actions runner base.
#
# Node and Playwright (including the browser binary) are installed PER JOB by the
# workflow (actions/setup-node + `npm ci` + `npx playwright install chromium`) —
# deliberately kept out of the image so it serves any Playwright version. This
# image only carries the browser system libraries, which Playwright's own
# `install-deps` doesn't cover on RHEL/UBI (it's Ubuntu-only).
#
# Validated 2026-07-09: `ldd` on the Playwright chromium binary reports no missing
# libraries with this set, and chromium launches on a native amd64 OpenShift node.
FROM quay.io/redhat-github-actions/runner:latest

USER root
RUN dnf install -y --setopt=install_weak_deps=False \
      alsa-lib atk at-spi2-atk at-spi2-core cups-libs libdrm libX11 \
      libXcomposite libXdamage libXext libXfixes libXrandr libxcb \
      libxkbcommon libxshmfence mesa-libgbm nss nspr pango cairo \
    && dnf clean all
USER $UID
