ARG FINAL_STAGE=prod
FROM us-docker.pkg.dev/gke-release/gcr.io/debian-base:trixie-v1.0.1-gke.0 AS prod
ARG CLOUD_SDK_VERSION
ENV CLOUD_SDK_VERSION=$CLOUD_SDK_VERSION
ENV PATH=/google-cloud-sdk/bin:$PATH
RUN groupadd -r -g 1000 cloudsdk && \
    useradd -r -u 1000 -m -s /bin/bash -g cloudsdk cloudsdk
RUN apt-get update -qqy && apt-get dist-upgrade -qqy && apt-get install -qqy --no-install-recommends \
        bash \
        ca-certificates \
        curl \
        media-types \
        tzdata \
        openssh-client \
        git \
        openjdk-25-jre-headless && \
    rm -rf /var/lib/apt/lists/*
RUN if [ `uname -m` = 'x86_64' ]; then echo -n "x86_64" > /tmp/arch; else echo -n "arm" > /tmp/arch; fi; \
    ARCH=`cat /tmp/arch` && \
    if [ -z "$CLOUD_SDK_VERSION" ]; then \
        SDK_URL="https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-linux-${ARCH}.tar.gz"; \
        SDK_TAR="google-cloud-cli-linux-${ARCH}.tar.gz"; \
    else \
        SDK_URL="https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-${CLOUD_SDK_VERSION}-linux-${ARCH}.tar.gz"; \
        SDK_TAR="google-cloud-cli-${CLOUD_SDK_VERSION}-linux-${ARCH}.tar.gz"; \
    fi && \
    curl -O "${SDK_URL}" && \
    tar xzf "${SDK_TAR}" && \
    rm "${SDK_TAR}" && \
    COMPONENTS="$(/google-cloud-sdk/bin/gcloud components list --format='value(id)' --filter='is_hidden=false AND state.name!="Not Available"')" && \
    # The filter above skips hidden gcloud-go, which this image includes for
    # vulnerability scanning.
    COMPONENTS="${COMPONENTS} gcloud-go" && \
    /google-cloud-sdk/install.sh --bash-completion=false --path-update=true --usage-reporting=false --additional-components ${COMPONENTS} && \
    # Force Python so this checks the bundled Python path, not bin/gocloud.
    if grep -v '^[[:space:]]*#' /google-cloud-sdk/bin/gcloud | grep -qE 'CLOUDSDK_USE_GOCLOUD[^[:cntrl:]]*!=[[:space:]]*["'\'']?0["'\'']?'; then \
        GCLOUD_PYTHON="$(CLOUDSDK_USE_GOCLOUD=0 gcloud info --format='value(basic.python_location)')"; \
    else \
        GCLOUD_PYTHON="$(gcloud info --format='value(basic.python_location)')"; \
    fi && \
    echo "gcloud uses Python at $GCLOUD_PYTHON" && \
    test "$GCLOUD_PYTHON" = /google-cloud-sdk/platform/bundledpythonunix/bin/python3 && \
    ! command -v python3 && \
    # Keep CLOUDSDK_USE_GOCLOUD=1 inline so older releases route to gocloud
    # without setting image ENV. Requires CLOUD_SDK_VERSION >= 594.0.0.
    if ! GOCLOUD_CHECK="$(CLOUDSDK_USE_GOCLOUD=1 \
        gcloud meta test --check-from-gocloud 2>&1)"; then \
        echo "$GOCLOUD_CHECK"; false; \
    fi && \
    case "$GOCLOUD_CHECK" in \
        *"CLOUDSDK_FROM_GOCLOUD: 1"*) ;; \
        *) echo "gcloud did not route through gocloud: $GOCLOUD_CHECK"; false ;; \
    esac && \
    gsutil version -l | grep -q "compiled crcmod: True" && \
    rm -rf /google-cloud-sdk/.install/.backup
RUN git config --system credential.'https://source.developers.google.com'.helper gcloud.sh
VOLUME ["/root/.config", "/root/.kube"]

FROM prod AS test
ARG INSTALL_COMPONENTS_TEST=false
RUN --mount=type=bind,source=release,target=/tmp/cloud-sdk-release,rw \
    if [ "$INSTALL_COMPONENTS_TEST" = "true" ]; then \
        ARCH=`cat /tmp/arch` && \
        cp "/tmp/cloud-sdk-release/linux_${ARCH}_components-2.json" "/tmp/cloud-sdk-release/components-2.json" && \
        cp "/tmp/cloud-sdk-release/linux_${ARCH}_components-vHEAD.json" "/tmp/cloud-sdk-release/components-vHEAD.json" && \
        export CLOUDSDK_COMPONENT_MANAGER_SNAPSHOT_URL="file:///tmp/cloud-sdk-release/components-2.json,file:///tmp/cloud-sdk-release/components-2-TESTING.json" && \
        /google-cloud-sdk/install.sh --bash-completion=false --path-update=true --usage-reporting=false && \
        gcloud components update && \
        gcloud components install TESTING; \
    fi

FROM ${FINAL_STAGE}
