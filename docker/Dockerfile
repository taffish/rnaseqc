ARG RNASEQC_VERSION=2.4.2
ARG RNASEQC_TAG=v2.4.2
ARG RNASEQC_COMMIT=21dbf60cc580a4ce9b5d0a8303ca2f04eb62aa47
ARG RNASEQC_BINARY_SHA256=5505022cec1c99fcd9d36e3b3ca22ebd2d0f547658ce52e4fa90d82dd1430926
ARG RNASEQC_BINARY_URL=https://github.com/getzlab/rnaseqc/releases/download/v2.4.2/rnaseqc.v2.4.2.linux.gz
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS fetcher

ARG RNASEQC_VERSION
ARG RNASEQC_TAG
ARG RNASEQC_COMMIT
ARG RNASEQC_BINARY_SHA256
ARG RNASEQC_BINARY_URL
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            gzip; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o rnaseqc.linux.gz \
      "${RNASEQC_BINARY_URL}"; \
    echo "${RNASEQC_BINARY_SHA256}  rnaseqc.linux.gz" | sha256sum -c -; \
    gzip -cd rnaseqc.linux.gz > /usr/local/bin/rnaseqc; \
    chmod 0755 /usr/local/bin/rnaseqc; \
    install -d \
      /opt/rnaseqc/share/doc/rnaseqc \
      /opt/rnaseqc/share/licenses/rnaseqc; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o /opt/rnaseqc/share/doc/rnaseqc/README.md \
      "https://raw.githubusercontent.com/getzlab/rnaseqc/${RNASEQC_TAG}/README.md"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o /opt/rnaseqc/share/doc/rnaseqc/Metrics.md \
      "https://raw.githubusercontent.com/getzlab/rnaseqc/${RNASEQC_TAG}/Metrics.md"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o /opt/rnaseqc/share/licenses/rnaseqc/LICENSE \
      "https://raw.githubusercontent.com/getzlab/rnaseqc/${RNASEQC_TAG}/LICENSE"; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o /opt/rnaseqc/share/licenses/rnaseqc/THIRD-PARTY-LICENSES.md \
      "https://raw.githubusercontent.com/getzlab/rnaseqc/${RNASEQC_TAG}/THIRD-PARTY-LICENSES.md"; \
    { \
      echo "name=RNA-SeQC"; \
      echo "version=${RNASEQC_VERSION}"; \
      echo "tag=${RNASEQC_TAG}"; \
      echo "commit=${RNASEQC_COMMIT}"; \
      echo "source=${RNASEQC_BINARY_URL}"; \
      echo "binary_sha256=${RNASEQC_BINARY_SHA256}"; \
      echo "repo=https://github.com/getzlab/rnaseqc"; \
      echo "release=https://github.com/getzlab/rnaseqc/releases/tag/${RNASEQC_TAG}"; \
    } > /opt/rnaseqc/share/doc/rnaseqc/source.txt

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG RNASEQC_VERSION
ARG RNASEQC_COMMIT
ARG RNASEQC_BINARY_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            file \
            grep; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=fetcher /usr/local/bin/rnaseqc /usr/local/bin/rnaseqc
COPY --from=fetcher /opt/rnaseqc /opt/rnaseqc

RUN set -eux; \
    install -d /opt/rnaseqc/share/testdata/smoke; \
    printf '%s\n' \
      'chr1	taf	gene	1	1000	.	+	.	gene_id "gene1"; gene_name "gene1";' \
      'chr1	taf	transcript	1	1000	.	+	.	gene_id "gene1"; transcript_id "gene1"; gene_name "gene1";' \
      'chr1	taf	exon	1	1000	.	+	.	gene_id "gene1"; transcript_id "gene1"; gene_name "gene1"; exon_number "1";' \
      > /opt/rnaseqc/share/testdata/smoke/genes.gtf; \
    printf '%s\n' \
      '@HD	VN:1.6	SO:coordinate' \
      '@SQ	SN:chr1	LN:2000' \
      'r1	0	chr1	100	255	50M	*	0	0	AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA	IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII' \
      > /opt/rnaseqc/share/testdata/smoke/reads.sam

RUN set -eux; \
    command -v rnaseqc >/dev/null; \
    command -v bash >/dev/null; \
    command -v file >/dev/null; \
    command -v grep >/dev/null; \
    rnaseqc --version 2>&1 | grep -Fx "RNASeQC ${RNASEQC_VERSION}" >/dev/null; \
    rnaseqc --help 2>&1 | grep -F "rnaseqc [gtf] [bam] [output]" >/dev/null; \
    rnaseqc --help 2>&1 | grep -F -- "--fasta=[fasta]" >/dev/null; \
    file "$(command -v rnaseqc)" | grep -F "x86-64" >/dev/null; \
    file "$(command -v rnaseqc)" | grep -F "statically linked" >/dev/null; \
    grep -F "commit=${RNASEQC_COMMIT}" /opt/rnaseqc/share/doc/rnaseqc/source.txt >/dev/null; \
    grep -F "binary_sha256=${RNASEQC_BINARY_SHA256}" /opt/rnaseqc/share/doc/rnaseqc/source.txt >/dev/null; \
    mkdir -p /tmp/rnaseqc-check; \
    cd /tmp/rnaseqc-check; \
    rnaseqc -u -s tiny --coverage --coverage-mask 0 --gene-length 50 --rpkm \
      /opt/rnaseqc/share/testdata/smoke/genes.gtf \
      /opt/rnaseqc/share/testdata/smoke/reads.sam \
      out >/tmp/rnaseqc-run.log 2>&1; \
    test -s out/tiny.metrics.tsv; \
    test -s out/tiny.gene_reads.gct; \
    test -s out/tiny.exon_reads.gct; \
    test -s out/tiny.gene_rpkm.gct; \
    test -s out/tiny.coverage.tsv; \
    grep -F "Sample	tiny" out/tiny.metrics.tsv >/dev/null; \
    grep -F "Mapping Rate" out/tiny.metrics.tsv >/dev/null; \
    grep -F "gene1" out/tiny.gene_reads.gct >/dev/null; \
    cd /; \
    rm -rf /tmp/rnaseqc-check /tmp/rnaseqc-run.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=rnaseqc
