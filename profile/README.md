randomcontainers builds up-to-date container images for open-source software, starting with command-line tools that have no official image or none that keeps up with upstream releases. The images are built on Ubuntu and Alpine for linux/amd64 and linux/arm64, run as a non-root user and come with build provenance attestations. They are unofficial builds, not affiliated with or endorsed by the upstream projects.

## Images

### Video and audio

| Image | What it does | `latest` includes |
|---|---|---|
| [yt-dlp](https://github.com/randomcontainers/yt-dlp) | Downloads video and audio from YouTube and many other sites | yt-dlp, FFmpeg, Deno |
| [streamlink](https://github.com/randomcontainers/streamlink) | Saves live streams from Twitch, YouTube and other sites | Streamlink, FFmpeg |
| [ffmpeg](https://github.com/randomcontainers/ffmpeg) | Converts, filters and streams audio and video | FFmpeg |
| [mediainfo](https://github.com/randomcontainers/mediainfo) | Reports the codecs, bit rates and tracks of video and audio files | MediaInfo, FFmpeg |
| [mkvtoolnix](https://github.com/randomcontainers/mkvtoolnix) | Creates, edits and extracts from Matroska and WebM files | MKVToolNix, FFmpeg, MediaInfo |
| [whisper-cpp](https://github.com/randomcontainers/whisper-cpp) | Transcribes and translates speech on the CPU (models not included) | whisper.cpp, FFmpeg |
| [vmaf](https://github.com/randomcontainers/vmaf) | Scores the quality of an encoded video against its source | VMAF, FFmpeg |
| [audiowaveform](https://github.com/randomcontainers/audiowaveform) | Generates waveform data and images from audio files | audiowaveform, FFmpeg |
| [ffmpeg-normalize](https://github.com/randomcontainers/ffmpeg-normalize) | Brings audio files and the sound of videos to the same loudness | ffmpeg-normalize, FFmpeg |
| [sox-ng](https://github.com/randomcontainers/sox-ng) | Converts and edits audio files, with effects, resampling, loudness and spectrograms | SoX_ng, FFmpeg |
| [srt](https://github.com/randomcontainers/srt) | Streams live video, sends files and tunnels TCP over SRT | SRT tools, FFmpeg |
| [shaka-packager](https://github.com/randomcontainers/shaka-packager) | Packages and encrypts video, audio and subtitles for DASH and HLS streaming | Shaka Packager, FFmpeg |
| [fluidsynth](https://github.com/randomcontainers/fluidsynth) | Renders MIDI files to WAV, FLAC, MP3 and other audio formats with SoundFont instruments (SoundFonts not included) | FluidSynth, FFmpeg |

### Image files

| Image | What it does | `latest` includes |
|---|---|---|
| [imagemagick](https://github.com/randomcontainers/imagemagick) | Converts and edits images | ImageMagick, Ghostscript |
| [exiftool](https://github.com/randomcontainers/exiftool) | Reads, writes and removes metadata in images, video and documents | ExifTool, ImageMagick |
| [jpegoptim](https://github.com/randomcontainers/jpegoptim) | Makes JPEG files smaller | jpegoptim, ImageMagick |
| [libjpeg-turbo](https://github.com/randomcontainers/libjpeg-turbo) | Rotates, crops and optimizes JPEG files losslessly, and converts images to and from JPEG | libjpeg-turbo, ExifTool |
| [libheif](https://github.com/randomcontainers/libheif) | Converts HEIC and AVIF photos, and encodes images as HEIC or AVIF | libheif, ExifTool |
| [libvips](https://github.com/randomcontainers/libvips) | Converts, resizes and makes thumbnails of images, including very large ones | libvips |
| [gifsicle](https://github.com/randomcontainers/gifsicle) | Optimizes and edits GIF animations, and makes them from video | Gifsicle, FFmpeg |
| [resvg](https://github.com/randomcontainers/resvg) | Renders SVG files to PNG, and converts SVG text to paths with usvg | resvg, usvg |
| [librsvg](https://github.com/randomcontainers/librsvg) | Converts SVG files to PNG, PDF, PostScript and SVG | rsvg-convert |
| [dcmtk](https://github.com/randomcontainers/dcmtk) | Reads, converts, compresses and renders DICOM medical images, and sends and receives them over the DICOM network protocol | DCMTK |
| [gdcm](https://github.com/randomcontainers/gdcm) | Converts DICOM files between transfer syntaxes, including JPEG 2000 and JPEG-LS, and dumps, de-identifies and sends them | GDCM |

### PDF and documents

| Image | What it does | `latest` includes |
|---|---|---|
| [ghostscript](https://github.com/randomcontainers/ghostscript) | Renders and converts PostScript and PDF files | Ghostscript |
| [qpdf](https://github.com/randomcontainers/qpdf) | Merges, splits, encrypts and repairs PDF files | qpdf, Ghostscript |
| [mupdf](https://github.com/randomcontainers/mupdf) | Renders, converts and edits PDF files, and converts EPUB and XPS | MuPDF |
| [poppler](https://github.com/randomcontainers/poppler) | Extracts text and images from PDF files and renders their pages | Poppler |
| [tesseract](https://github.com/randomcontainers/tesseract) | Reads text in scans and photos (OCR), with the English model | Tesseract, Poppler |
| [weasyprint](https://github.com/randomcontainers/weasyprint) | Turns HTML and CSS into PDF documents laid out for print | WeasyPrint, qpdf |
| [latexindent](https://github.com/randomcontainers/latexindent) | Indents LaTeX source files and aligns tables, with settings from YAML files | latexindent |
| [jupytext](https://github.com/randomcontainers/jupytext) | Converts Jupyter notebooks to scripts or Markdown and back, and keeps both in sync | Jupytext |

### Development

| Image | What it does | `latest` includes |
|---|---|---|
| [graphviz](https://github.com/randomcontainers/graphviz) | Draws graphs written in the DOT language | Graphviz |
| [doxygen](https://github.com/randomcontainers/doxygen) | Generates documentation from comments in source code | Doxygen, Graphviz |
| [sphinx](https://github.com/randomcontainers/sphinx) | Builds documentation from reStructuredText into HTML, LaTeX, ePub and man pages | Sphinx, Graphviz |
| [mdbook](https://github.com/randomcontainers/mdbook) | Builds books and documentation sites from Markdown files, with search and a live preview server | mdBook |
| [yamllint](https://github.com/randomcontainers/yamllint) | Checks YAML files for syntax errors and formatting problems | yamllint |
| [check-jsonschema](https://github.com/randomcontainers/check-jsonschema) | Validates JSON, YAML and TOML files against a JSON Schema, with schemas for CI configuration | check-jsonschema |
| [tombi](https://github.com/randomcontainers/tombi) | Formats and lints TOML files, with the Cargo.toml and pyproject.toml schemas built in | Tombi |
| [jsonnet](https://github.com/randomcontainers/jsonnet) | Evaluates, formats and lints Jsonnet configuration | Jsonnet (Go implementation) |
| [libxml2](https://github.com/randomcontainers/libxml2) | Checks, validates, formats and transforms XML files | libxml2, libxslt |
| [xmlstarlet](https://github.com/randomcontainers/xmlstarlet) | Queries, edits, validates, transforms and formats XML files | XMLStarlet |
| [xmlsec1](https://github.com/randomcontainers/xmlsec1) | Signs, verifies, encrypts and decrypts XML files | xmlsec |
| [codespell](https://github.com/randomcontainers/codespell) | Finds and fixes common misspellings in source code and documentation | codespell |
| [gettext](https://github.com/randomcontainers/gettext) | Extracts, merges, checks and compiles translation catalogs with xgettext, msgmerge and msgfmt, and fills in templates with envsubst | GNU gettext |
| [typos](https://github.com/randomcontainers/typos) | Finds and fixes misspellings in source code, including words inside identifiers | typos |
| [dos2unix](https://github.com/randomcontainers/dos2unix) | Converts line endings between DOS, Unix and old Mac text files | dos2unix |
| [vale](https://github.com/randomcontainers/vale) | Checks prose in Markdown, HTML and code comments against your style rules (styles not included) | Vale |
| [clang-format](https://github.com/randomcontainers/clang-format) | Formats C, C++, Java, JavaScript and other source code to a configured style | clang-format |
| [djlint](https://github.com/randomcontainers/djlint) | Lints and reformats HTML templates for Django, Jinja, Nunjucks and other template languages | djLint |
| [copier](https://github.com/randomcontainers/copier) | Generates projects from templates in Git repositories or local directories, and updates them when the template changes | Copier, Git, OpenSSH client |
| [cookiecutter](https://github.com/randomcontainers/cookiecutter) | Generates projects from templates in Git repositories, zip files or local directories, asking for the values to fill in | Cookiecutter, Git, OpenSSH client |
| [subversion](https://github.com/randomcontainers/subversion) | Checks out, commits, branches and merges in Subversion repositories, and creates, dumps and mirrors them | Subversion, OpenSSH client |
| [cppcheck](https://github.com/randomcontainers/cppcheck) | Finds bugs and undefined behavior in C and C++ code by static analysis | Cppcheck |
| [lizard](https://github.com/randomcontainers/lizard) | Measures the cyclomatic complexity, length and parameter count of functions in C, C++, Java, Python and over 20 other languages | Lizard, Cppcheck |
| [cloc](https://github.com/randomcontainers/cloc) | Counts blank, comment and code lines in source files, archives and git commits, and the lines that changed between two versions | cloc |
| [ast-grep](https://github.com/randomcontainers/ast-grep) | Searches, lints and rewrites code with patterns that match its syntax tree | ast-grep |
| [protoc](https://github.com/randomcontainers/protoc) | Generates code from Protocol Buffers .proto files | protoc |
| [thrift](https://github.com/randomcontainers/thrift) | Generates code from Apache Thrift IDL files and checks them for breaking changes | Apache Thrift compiler |
| [swig](https://github.com/randomcontainers/swig) | Generates the wrapper code that makes C and C++ libraries callable from Python, Java, C#, Go, JavaScript, Ruby and other languages | SWIG |
| [iverilog](https://github.com/randomcontainers/iverilog) | Compiles and simulates Verilog and SystemVerilog designs | Icarus Verilog |
| [yosys](https://github.com/randomcontainers/yosys) | Synthesizes Verilog designs into netlists for FPGAs and standard cells | Yosys |
| [duckdb](https://github.com/randomcontainers/duckdb) | Runs SQL queries on CSV, Parquet and JSON files and on DuckDB databases | DuckDB |
| [postgresql-client](https://github.com/randomcontainers/postgresql-client) | Runs SQL on PostgreSQL servers with psql, and backs up and restores databases | PostgreSQL client tools |
| [pgcli](https://github.com/randomcontainers/pgcli) | Queries PostgreSQL databases with auto-completion and syntax highlighting, interactively or from SQL files | pgcli, PostgreSQL client tools |
| [freetds](https://github.com/randomcontainers/freetds) | Runs SQL and copies tables on Microsoft SQL Server and Sybase ASE with tsql, bsqldb and freebcp | FreeTDS |
| [goose](https://github.com/randomcontainers/goose) | Applies and rolls back SQL migrations on PostgreSQL, MySQL, SQLite, SQL Server, ClickHouse and other databases | goose (pressly/goose) |
| [squawk](https://github.com/randomcontainers/squawk) | Lints PostgreSQL migrations for statements that lock or rewrite tables or break running clients, and formats SQL | squawk |
| [lnav](https://github.com/randomcontainers/lnav) | Views, merges and searches log files and queries them with SQL, in the terminal or from scripts | lnav |
| [opentofu](https://github.com/randomcontainers/opentofu) | Plans and applies infrastructure changes written in the OpenTofu language | OpenTofu, Git, OpenSSH client |
| [terragrunt](https://github.com/randomcontainers/terragrunt) | Runs OpenTofu across many units of infrastructure code in dependency order, with configuration shared through includes and stacks | Terragrunt, OpenTofu, Git, OpenSSH client |
| [doctl](https://github.com/randomcontainers/doctl) | Manages Droplets, Kubernetes clusters, databases and other DigitalOcean resources | doctl, OpenSSH client |

### Files and networks

| Image | What it does | `latest` includes |
|---|---|---|
| [7zip](https://github.com/randomcontainers/7zip) | Creates and extracts 7z, zip, tar and many other archives | 7-Zip |
| [zstd](https://github.com/randomcontainers/zstd) | Compresses and decompresses .zst files, trains dictionaries and makes binary patches | Zstandard |
| [ugrep](https://github.com/randomcontainers/ugrep) | Searches files, archives and compressed files, and the text of PDF files | ugrep, Poppler |
| [yara](https://github.com/randomcontainers/yara) | Scans files for malware and other content described by YARA rules | YARA, 7-Zip |
| [yara-x](https://github.com/randomcontainers/yara-x) | Scans files with YARA rules using YARA-X, the successor of YARA, and compiles and formats rule files | YARA-X, 7-Zip |
| [par2cmdline](https://github.com/randomcontainers/par2cmdline) | Creates PAR2 recovery files and uses them to verify and repair damaged or missing files | par2cmdline, 7-Zip |
| [xdelta](https://github.com/randomcontainers/xdelta) | Makes compact patches between two versions of a file, and applies, merges and inspects them | xdelta3 |
| [sleuthkit](https://github.com/randomcontainers/sleuthkit) | Lists, extracts and recovers files, including deleted ones, from disk images, and builds file system timelines | The Sleuth Kit |
| [rsync](https://github.com/randomcontainers/rsync) | Copies and synchronizes files, sending only what changed | rsync |
| [azcopy](https://github.com/randomcontainers/azcopy) | Copies files to and from Azure Storage, and from Amazon S3 and Google Cloud Storage into Azure Blob Storage | AzCopy |
| [httrack](https://github.com/randomcontainers/httrack) | Copies a website to a local folder with working links, and updates the copy later | HTTrack |
| [internetarchive](https://github.com/randomcontainers/internetarchive) | Searches, downloads and uploads items on the Internet Archive (archive.org) and edits their metadata | internetarchive |
| [openssh-client](https://github.com/randomcontainers/openssh-client) | Logs in to SSH servers, copies files with scp and sftp, and manages keys | OpenSSH client |
| [openldap-client](https://github.com/randomcontainers/openldap-client) | Searches and changes LDAP directories, including Active Directory, with ldapsearch, ldapmodify and ldappasswd | OpenLDAP client |
| [iperf3](https://github.com/randomcontainers/iperf3) | Measures network throughput between two hosts | iperf3 |
| [fio](https://github.com/randomcontainers/fio) | Measures the bandwidth, IOPS and latency of disks, file systems and storage volumes | fio |
| [nmap](https://github.com/randomcontainers/nmap) | Discovers hosts and services and scans ports, with Ncat and Nping | Nmap |
| [sslscan](https://github.com/randomcontainers/sslscan) | Lists the TLS versions, cipher suites and key exchange groups a server accepts, and checks its certificate | sslscan, Nmap |
| [fping](https://github.com/randomcontainers/fping) | Pings many hosts at once and reports which of them answer | fping |
| [mtr](https://github.com/randomcontainers/mtr) | Traces the route to a host and measures packet loss and latency for every hop | mtr, dig, fping |
| [dig](https://github.com/randomcontainers/dig) | Queries DNS servers and sends dynamic updates | BIND 9 client tools |
| [tcpdump](https://github.com/randomcontainers/tcpdump) | Captures and decodes network packets | tcpdump |
| [tcpreplay](https://github.com/randomcontainers/tcpreplay) | Replays capture files onto a network interface, and rewrites, splits and inspects them | Tcpreplay, tcpdump |
| [tshark](https://github.com/randomcontainers/tshark) | Captures and decodes network traffic with Wireshark's dissectors, without the GUI | TShark, tcpdump |
| [snort3](https://github.com/randomcontainers/snort3) | Runs Snort intrusion detection rules against packet captures and live traffic | Snort 3 |
| [sipp](https://github.com/randomcontainers/sipp) | Places and answers SIP calls from XML scenarios, for load and functional tests of VoIP servers | SIPp |
| [openssl](https://github.com/randomcontainers/openssl) | Makes keys and certificates and tests TLS connections | OpenSSL |
| [gnupg](https://github.com/randomcontainers/gnupg) | Encrypts, signs and verifies files with OpenPGP and S/MIME keys | GnuPG |
| [minisign](https://github.com/randomcontainers/minisign) | Signs files and verifies signatures, with post-quantum SLH-DSA keys by default and Ed25519 keys as an option | Minisign |
| [imessage-exporter](https://github.com/randomcontainers/imessage-exporter) | Exports iMessage and SMS conversations from a Mac's chat.db or an iPhone backup to text or HTML | imessage-exporter, ImageMagick, FFmpeg |

### Genomics

| Image | What it does | `latest` includes |
|---|---|---|
| [bowtie2](https://github.com/randomcontainers/bowtie2) | Aligns short sequencing reads to a reference genome and builds and inspects its indexes | Bowtie 2, Samtools, bgzip, tabix |
| [minimap2](https://github.com/randomcontainers/minimap2) | Aligns long reads, assembly contigs, RNA and short reads to a reference genome | Minimap2, Samtools, bgzip, tabix |
| [samtools](https://github.com/randomcontainers/samtools) | Sorts, indexes and converts aligned sequencing reads in SAM, BAM and CRAM files | Samtools, BCFtools, bgzip, tabix |
| [bcftools](https://github.com/randomcontainers/bcftools) | Calls, filters, merges and queries genetic variants in VCF and BCF files | BCFtools, bgzip, tabix |

The default images that add other tools are also published under their own names, with the same contents and no slim tags: `yt-dlp-ffmpeg`, `streamlink-ffmpeg`, `mediainfo-ffmpeg`, `mkvtoolnix-ffmpeg-mediainfo`, `whisper-cpp-ffmpeg`, `vmaf-ffmpeg`, `audiowaveform-ffmpeg`, `srt-ffmpeg`, `shaka-packager-ffmpeg`, `fluidsynth-ffmpeg`, `ffmpeg-normalize-ffmpeg`, `sox-ng-ffmpeg`, `imagemagick-ghostscript`, `exiftool-imagemagick`, `jpegoptim-imagemagick`, `libjpeg-turbo-exiftool`, `libheif-exiftool`, `gifsicle-ffmpeg`, `qpdf-ghostscript`, `tesseract-poppler`, `weasyprint-qpdf`, `doxygen-graphviz`, `sphinx-graphviz`, `pgcli-postgresql-client`, `opentofu-openssh-client`, `terragrunt-opentofu-openssh-client`, `doctl-openssh-client`, `copier-openssh-client`, `cookiecutter-openssh-client`, `subversion-openssh-client`, `ugrep-poppler`, `yara-7zip`, `yara-x-7zip`, `tshark-tcpdump`, `tcpreplay-tcpdump`, `bowtie2-samtools`, `minimap2-samtools`, `samtools-bcftools`, `imessage-exporter-imagemagick-ffmpeg`, `lizard-cppcheck`, `par2cmdline-7zip`, `sslscan-nmap` and `mtr-dig-fping`. `check-jsonschema-yamllint` and `yosys-iverilog` are published the same way but are not default images: they add yamllint to check-jsonschema and Icarus Verilog to Yosys. Where a default image adds another tool from this list, it is that tool's `slim` build: ImageMagick in `exiftool`, `jpegoptim` and `imessage-exporter`, for example, has no Ghostscript.

## Pulling

The images are published to the GitHub Container Registry as `ghcr.io/randomcontainers/<name>`:

```sh
docker pull ghcr.io/randomcontainers/yt-dlp
```

The images run in UTC. Images built since November 2026 include the time zone database, so `-e TZ=Europe/Berlin` or any other zone name sets local time.

## Default and slim

`latest` is the tool plus what it most often needs, so common tasks work without extra setup. `slim` is the tool and its own runtime dependencies only, for building your own image on a base that stays up to date. Tools that need nothing extra, such as FFmpeg, Ghostscript and Nmap, have the same image under `latest` and `slim`.

Alpine builds are tagged `alpine` and `slim-alpine`. Each image's README lists every tag.

## Updates

A new upstream release is picked up once it is a day old. Between releases, the tags of each tool's current version are rebuilt when the base image changes and at least every 7 days, and the default tags also when a tool included in the default image changes. Tags of older versions stay as they were last built. Tags that name a distro release, such as `<version>-ubuntu26.04`, are no longer rebuilt once the images move to the next release. Because tags are rebuilt in place, pin a digest where you need the same image every time. Each image's README describes how its upstream releases are picked up.

## Verifying

Every image is built in the repository of the same name, and its attestation is signed by the shared build workflow in [randomcontainers/ci](https://github.com/randomcontainers/ci). The GitHub CLI needs both repositories to check it:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/<name>:<tag> \
  --repo randomcontainers/<name> --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/<name>:<tag> \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/<name>
```

## Request a tool

To suggest a tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form. [CONTRIBUTING.md](https://github.com/randomcontainers/.github/blob/main/CONTRIBUTING.md) describes what makes a good fit and how packages are built.
