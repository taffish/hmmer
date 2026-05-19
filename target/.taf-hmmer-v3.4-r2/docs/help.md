taf-hmmer 3.4-r2

TAFFISH wrapper for HMMER, a suite for profile-HMM construction, sequence
homology search, domain annotation, and bundled Easel sequence/alignment tools.

Usage:
  taf-hmmer [TAF-APP-OPTION]
  taf-hmmer [HMMER-CMD] [HMMER-ARGS...]
  taf-hmmer -- [ENTRYPOINT-OPTION]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Recommended commands:
  taf-hmmer hmmbuild family.hmm family.sto
  taf-hmmer hmmsearch --tblout hits.tbl family.hmm proteins.fa
  taf-hmmer hmmpress profiles.hmm
  taf-hmmer hmmscan --domtblout domains.tbl profiles.hmm query.fa
  taf-hmmer hmmalign family.hmm proteins.fa > aligned.sto
  taf-hmmer phmmer query.fa proteins.fa
  taf-hmmer jackhmmer -N 3 query.fa proteins.fa
  taf-hmmer nhmmer dna_query.fa dna_targets.fa
  taf-hmmer makehmmerdb dna_targets.fa dna_targets.hmmerdb
  taf-hmmer esl-reformat fasta alignment.sto > alignment.fa

Help and version:
  taf-hmmer --help             TAFFISH app help
  taf-hmmer --version          TAFFISH package version
  taf-hmmer                    HMMER suite summary from this app
  taf-hmmer -- --help          HMMER suite summary from this app
  taf-hmmer -- --version       HMMER version line from this app
  taf-hmmer hmmbuild -h        Upstream hmmbuild help
  taf-hmmer hmmsearch -h       Upstream hmmsearch help
  taf-hmmer hmmscan -h         Upstream hmmscan help
  taf-hmmer esl-reformat -h    Upstream Easel miniapp help

Public HMMER commands:
  alimask, hmmalign, hmmbuild, hmmconvert, hmmemit, hmmfetch, hmmlogo,
  hmmpgmd, hmmpgmd_shard, hmmpress, hmmscan, hmmsearch, hmmsim, hmmstat,
  jackhmmer, phmmer, nhmmer, nhmmscan, makehmmerdb.

Bundled Easel miniapps:
  easel plus esl-* tools for sequence/alignment fetch, mask, shuffle,
  translate, reformat, statistics, and related format work.

Notes:
  HMMER is a suite and has no single upstream command named hmmer. For normal
  work, explicitly name the upstream executable, such as taf-hmmer hmmsearch.
  gzip and gunzip are included for compressed HMM, sequence, and alignment
  inputs. Pfam, Dfam, UniProt, and other databases are not bundled.
  MPI is not enabled. hmmpgmd and hmmpgmd_shard are installed, but TAFFISH does
  not manage persistent daemon deployment, networking, or ports.
  Upstream tutorial files and Userguide.pdf are in /opt/hmmer/share/doc/hmmer.

Container:
  image: ghcr.io/taffish/hmmer:3.4-r2
  native platform: linux/amd64
  Docker/Podman embed --platform linux/amd64 for arm64-host emulation.

Upstream:
  homepage: http://hmmer.org/
  source:   https://github.com/EddyRivasLab/hmmer
  release:  hmmer-3.4
  license:  BSD-3-Clause
  citation: Eddy 2008; Eddy 2011
