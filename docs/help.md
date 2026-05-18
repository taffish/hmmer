taf-hmmer 3.4-r1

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

Recommended command-mode form:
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
  taf-hmmer --help                 TAFFISH app help
  taf-hmmer --version              TAFFISH package version
  taf-hmmer                        HMMER suite summary from this app
  taf-hmmer -- --help              HMMER suite summary from this app
  taf-hmmer -- --version           HMMER version line from this app
  taf-hmmer hmmbuild -h            Upstream hmmbuild help
  taf-hmmer hmmsearch -h           Upstream hmmsearch help
  taf-hmmer hmmscan -h             Upstream hmmscan help
  taf-hmmer esl-reformat -h        Upstream Easel miniapp help

Public HMMER commands:
  alimask
  hmmalign
  hmmbuild
  hmmconvert
  hmmemit
  hmmfetch
  hmmlogo
  hmmpgmd
  hmmpgmd_shard
  hmmpress
  hmmscan
  hmmsearch
  hmmsim
  hmmstat
  jackhmmer
  phmmer
  nhmmer
  nhmmscan
  makehmmerdb

Bundled Easel miniapps:
  easel, esl-afetch, esl-alimanip, esl-alimap, esl-alimask,
  esl-alimerge, esl-alipid, esl-alirev, esl-alistat, esl-compalign,
  esl-compstruct, esl-construct, esl-histplot, esl-mask, esl-mixdchlet,
  esl-reformat, esl-selectn, esl-seqrange, esl-seqstat, esl-sfetch,
  esl-shuffle, esl-ssdraw, esl-translate, esl-weight

Common HMMER command roles:
  hmmbuild      Build a profile HMM from a multiple sequence alignment
  hmmsearch     Search a sequence database with a profile HMM
  hmmpress      Prepare an HMM database for hmmscan
  hmmscan       Scan query sequences against a pressed HMM database
  hmmalign      Align sequences to a profile HMM
  hmmfetch      Retrieve HMMs from an HMM file or indexed HMM database
  hmmstat       Summarize HMM files
  hmmemit       Emit consensus or sampled sequences from a profile HMM
  hmmconvert    Convert HMM formats
  hmmlogo       Generate profile-logo data
  phmmer        Search protein sequences with a protein query sequence
  jackhmmer     Iterative protein sequence search
  nhmmer        Search nucleotide sequences
  nhmmscan      Scan nucleotide queries against an HMM database
  makehmmerdb   Build an nhmmer database for nucleotide targets

Notes:
  - HMMER is a suite and has no single upstream command named hmmer. For normal
    work, explicitly name the upstream executable: taf-hmmer hmmsearch ...
  - taf-hmmer --help and taf-hmmer --version are handled by the TAFFISH wrapper.
    Use taf-hmmer hmmbuild -h or taf-hmmer -- --help for HMMER-side help.
  - The app's default entrypoint only prints a concise HMMER command summary or
    version line. It does not replace upstream command-specific help.
  - gzip and gunzip are included because HMMER/Easel can read gzip-compressed
    HMM, sequence, and alignment inputs through external gzip commands.
  - Easel miniapps are included because they are bundled with the official HMMER
    release and are useful for sequence/alignment format conversion and stats.
  - Pfam, Dfam, UniProt, and other profile/sequence databases are not bundled.
    Download, build, press, or mount the databases you need.
  - This build does not enable MPI. Standard thread options such as --cpu and
    HMMER_NCPU are available where upstream commands support them.
  - hmmpgmd and hmmpgmd_shard are installed, but TAFFISH does not manage
    persistent daemon deployment, host networking, or port exposure for them.
  - Upstream tutorial files and Userguide.pdf are available inside the image at
    /opt/hmmer/share/doc/hmmer.

Container:
  image: ghcr.io/taffish/hmmer:3.4-r1
  supported backends: apptainer, podman, docker
  supported native platforms: linux/amd64

Platform notes:
  - Docker and Podman calls embed --platform linux/amd64 so arm64 hosts can use
    amd64 emulation for the complete suite.
  - HMMER 3.4 can compile many native arm64 command paths, but makehmmerdb's
    FM-index workflow reports an SSE-only limitation on native arm64. This app
    therefore publishes the complete HMMER suite as linux/amd64 native rather
    than a partial native arm64 build.
  - Apptainer on non-amd64 hosts depends on local platform/emulation support.

Upstream:
  project: HMMER
  homepage: http://hmmer.org/
  source:   https://github.com/EddyRivasLab/hmmer
  release:  https://github.com/EddyRivasLab/hmmer/releases/tag/hmmer-3.4
  download: http://eddylab.org/software/hmmer/hmmer-3.4.tar.gz
  license: BSD-3-Clause
  citation: Eddy 2008; Eddy 2011
  doi: 10.1371/journal.pcbi.1000069; 10.1371/journal.pcbi.1002195
  pmid: 18516236; 22039361
