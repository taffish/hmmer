FROM debian:12-slim AS builder

ARG HMMER_VERSION=3.4
ARG HMMER_SOURCE_SHA256=ca70d94fd0cf271bd7063423aabb116d42de533117343a9b27a65c17ff06fbf3

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/hmmer

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "http://eddylab.org/software/hmmer/hmmer-${HMMER_VERSION}.tar.gz" \
      -o hmmer.tar.gz; \
    echo "${HMMER_SOURCE_SHA256}  hmmer.tar.gz" | sha256sum -c -; \
    tar -xzf hmmer.tar.gz; \
    cd "hmmer-${HMMER_VERSION}"; \
    ./configure --prefix=/opt/hmmer; \
    make -j"$(nproc)"; \
    make install; \
    make -C easel install; \
    mkdir -p /opt/hmmer/share/doc/hmmer; \
    cp -a README.md INSTALL LICENSE RELEASE-3.4.md Userguide.pdf tutorial /opt/hmmer/share/doc/hmmer/; \
    cp -a easel/README.md /opt/hmmer/share/doc/hmmer/EASEL-README.md; \
    cp -a easel/LICENSE /opt/hmmer/share/doc/hmmer/EASEL-LICENSE; \
    /opt/hmmer/bin/hmmbuild -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmsearch -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/esl-reformat -h 2>&1 | grep -F "Usage:" >/dev/null

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            gzip; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/hmmer /opt/hmmer
COPY docker/taf-hmmer-entrypoint /usr/local/bin/taf-hmmer-entrypoint

ENV PATH=/opt/hmmer/bin:${PATH}
ENV MANPATH=/opt/hmmer/share/man
ENV HMMER_HOME=/opt/hmmer

RUN set -eux; \
    chmod 0755 /usr/local/bin/taf-hmmer-entrypoint; \
    for exe in \
      taf-hmmer-entrypoint \
      alimask \
      hmmalign \
      hmmbuild \
      hmmconvert \
      hmmemit \
      hmmfetch \
      hmmlogo \
      hmmpgmd \
      hmmpgmd_shard \
      hmmpress \
      hmmscan \
      hmmsearch \
      hmmsim \
      hmmstat \
      jackhmmer \
      phmmer \
      nhmmer \
      nhmmscan \
      makehmmerdb \
      easel \
      esl-afetch \
      esl-alimanip \
      esl-alimap \
      esl-alimask \
      esl-alimerge \
      esl-alipid \
      esl-alirev \
      esl-alistat \
      esl-compalign \
      esl-compstruct \
      esl-construct \
      esl-histplot \
      esl-mask \
      esl-mixdchlet \
      esl-reformat \
      esl-selectn \
      esl-seqrange \
      esl-seqstat \
      esl-sfetch \
      esl-shuffle \
      esl-ssdraw \
      esl-translate \
      esl-weight \
      gzip \
      gunzip; do \
        command -v "${exe}" >/dev/null; \
    done; \
    hmmbuild -h 2>&1 | grep -F "# HMMER 3.4" >/dev/null; \
    hmmsearch -h 2>&1 | grep -F "# HMMER 3.4" >/dev/null; \
    ldd /opt/hmmer/bin/hmmsearch >/dev/null; \
    ldd /opt/hmmer/bin/esl-reformat >/dev/null

RUN set -eux; \
    mkdir -p /tmp/hmmer-check; \
    cd /tmp/hmmer-check; \
    cp /opt/hmmer/share/doc/hmmer/tutorial/fn3.sto .; \
    cp /opt/hmmer/share/doc/hmmer/tutorial/7LESS_DROME .; \
    hmmbuild fn3.hmm fn3.sto >/dev/null; \
    hmmstat fn3.hmm | grep -F "fn3" >/dev/null; \
    hmmemit -c fn3.hmm > fn3-consensus.fa; \
    test -s fn3-consensus.fa; \
    hmmsearch --tblout hits.tbl fn3.hmm 7LESS_DROME >/dev/null; \
    grep -F "7LESS_DROME" hits.tbl >/dev/null; \
    gzip -c fn3.hmm > fn3.hmm.gz; \
    hmmstat fn3.hmm.gz | grep -F "fn3" >/dev/null; \
    hmmpress fn3.hmm >/dev/null; \
    hmmscan --tblout scan.tbl fn3.hmm fn3-consensus.fa >/dev/null; \
    grep -F "fn3" scan.tbl >/dev/null; \
    esl-reformat fasta fn3.sto > fn3.fa; \
    esl-seqstat fn3.fa | grep -F "Number of sequences" >/dev/null; \
    cd /; \
    rm -rf /tmp/hmmer-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=hmmer
