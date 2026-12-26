# Patch Rewards Program Scope

Last updated: 2026-12-07

For additional information: https://bughunters.google.com/open-source-security/patch-rewards

At this time, we are only accepting reports for patches in Tier 1 projects, as
well as patches that fix an issue reported by Google. This is a temporary pause
while we evaluate changes to the program, and we commit to giving an update in
Q1 2027.

Currently, the projects in-scope are as follows:

## Tier 1

Package                                                                                        | Month Added     | Area
---------------------------------------------------------------------------------------------- | --------------- | ----
[libjpeg](https://libjpeg.sourceforge.net/)                                                    | Prior to 1/2025 | Core infrastructure data parsers
[libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo)                                | Prior to 1/2025 | Core infrastructure data parsers
[libpng](https://github.com/pnggroup/libpng)                                                   | Prior to 1/2025 | Core infrastructure data parsers
[giflib](https://giflib.sourceforge.net/)                                                      | Prior to 1/2025 | Core infrastructure data parsers
[zlib](https://zlib.net/)                                                                      | Prior to 1/2025 | Core infrastructure data parsers
[libxml2](https://gitlab.gnome.org/GNOME/libxml2)                                              | Prior to 1/2025 | Core infrastructure data parsers
[protobuf](https://github.com/protocolbuffers/protobuf)                                        | 1/2025          | Core infrastructure data parsers
[flatbuffers](https://github.com/google/flatbuffers)                                           | 1/2025          | Core infrastructure data parsers
[grpc_proto](https://github.com/grpc/grpc-proto)                                               | 1/2025          | Core infrastructure data parsers
[grpc](https://github.com/grpc/grpc)                                                           | 1/2025          | Core infrastructure data parsers
[protoc_gen_validate](https://github.com/bufbuild/protoc-gen-validate)                         | 1/2025          | Core infrastructure data parsers
[libpcap](https://github.com/the-tcpdump-group/libpcap)                                        | 1/2025          | Core infrastructure data parsers
[libwebp](https://chromium.googlesource.com/webm/libwebp)                                      | 1/2025          | Core infrastructure data parsers
[libgif](https://sourceforge.net/projects/giflib/)                                             | 1/2025          | Core infrastructure data parsers
[libtiff](https://libtiff.gitlab.io/libtiff/)                                                  | 1/2025          | Core infrastructure data parsers
[jpegxl](https://github.com/libjxl/libjxl)                                                     | 1/2025          | Core infrastructure data parsers
[libvpx](https://www.webmproject.org/code/)                                                    | 1/2025          | Core infrastructure data parsers
[libogg](https://gitlab.xiph.org/xiph/ogg)                                                     | 1/2025          | Core infrastructure data parsers
[libavif](https://github.com/aomediacodec/libavif)                                             | 1/2025          | Core infrastructure data parsers
[ffmpeg](https://git.ffmpeg.org/ffmpeg.git)                                                    | 1/2025          | Core infrastructure data parsers
[Envoy proxy](https://www.envoyproxy.io/)                                                      | Prior to 1/2025 | Critical software used for cloud computing
[xds](https://github.com/cncf/xds)                                                             | 1/2025          | Critical software used for cloud computing
[Apache httpd](https://github.com/apache/httpd)                                                | Prior to 1/2025 | High-profile web and mail servers
[lighttpd](https://git.lighttpd.net/lighttpd/lighttpd1.4)                                      | Prior to 1/2025 | High-profile web and mail servers
[nginx](https://github.com/nginx/nginx)                                                        | Prior to 1/2025 | High-profile web and mail servers
[Sendmail](https://www.proofpoint.com/us/products/email-protection/open-source-email-solution) | Prior to 1/2025 | High-profile web and mail servers
[Postfix](https://www.postfix.org/)                                                            | Prior to 1/2025 | High-profile web and mail servers
[Exim](https://github.com/Exim/exim)                                                           | Prior to 1/2025 | High-profile web and mail servers
[Dovecot](https://github.com/dovecot/core)                                                     | Prior to 1/2025 | High-profile web and mail servers
[Chromium](https://source.chromium.org/chromium/chromium/src)                                  | Prior to 1/2025 | Open source foundations of Chrome and Android
[Blink](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/)              | Prior to 1/2025 | Open source foundations of Chrome and Android
[AOSP](http://source.android.com/)                                                             | Prior to 1/2025 | Open source foundations of Chrome and Android
[OpenSSL](https://www.openssl.org/)                                                            | Prior to 1/2025 | Other essential libraries
[Mozilla NSS](https://firefox-source-docs.mozilla.org/security/nss/index.html)                 | Prior to 1/2025 | Other essential libraries
[Tink](https://developers.google.com/tink)                                                     | Prior to 1/2025 | Other essential libraries
[highwayhash](https://github.com/google/highwayhash)                                           | 1/2025          | Other essential libraries
[tz](https://github.com/eggert/tz)                                                             | 1/2025          | Other essential libraries
[icu](https://github.com/unicode-org/icu)                                                      | 1/2025          | Other essential libraries
[re2](https://github.com/google/re2)                                                           | 1/2025          | Other essential libraries
[elfutils](https://sourceware.org/git/elfutils.git)                                            | 1/2025          | Other essential libraries
[libzip](https://github.com/nih-at/libzip)                                                     | 1/2025          | Other essential libraries
[lz4](https://github.com/lz4/lz4)                                                              | 1/2025          | Other essential libraries
[tensorflow](https://github.com/tensorflow/tensorflow)                                         | 1/2025          | Other essential libraries
[BoringSSL](https://boringssl.googlesource.com/boringssl)                                      | 1/2025          | Other essential libraries
[nsjail](https://github.com/google/nsjail)                                                     | 7/2026          | Other essential libraries
[OpenSSH](https://www.openssh.com/)                                                            | Prior to 1/2025 | Other high-impact network services
[OpenVPN](https://openvpn.net/source-code/)                                                    | Prior to 1/2025 | Other high-impact network services
[BIND](https://github.com/isc-projects/bind9)                                                  | Prior to 1/2025 | Other high-impact network services
[ISC DHCP](https://github.com/isc-projects/dhcp)                                               | Prior to 1/2025 | Other high-impact network services
[University of Delaware NTPD](https://github.com/ntp-project/ntp)                              | Prior to 1/2025 | Other high-impact network services
[ares](https://github.com/c-ares/c-ares)                                                       | 1/2025          | Other high-impact network services
[WordPress](https://wordpress.org/download/source/)                                            | Prior to 1/2025 | Popular CMS platforms
[Joomla](https://github.com/joomla/joomla-cms)                                                 | Prior to 1/2025 | Popular CMS platforms
[Drupal](https://github.com/drupal/drupal)                                                     | Prior to 1/2025 | Popular CMS platforms
[Magento](https://github.com/magento/magento2)                                                 | Prior to 1/2025 | Popular CMS platforms
[PrestaShop](https://github.com/PrestaShop/PrestaShop)                                         | Prior to 1/2025 | Popular CMS platforms
[OpenCart](https://github.com/opencart/opencart)                                               | Prior to 1/2025 | Popular CMS platforms
[Typo3](https://github.com/TYPO3/typo3)                                                        | Prior to 1/2025 | Popular CMS platforms
[Angular](https://github.com/angular/angular)                                                  | Prior to 1/2025 | Popular web frameworks and libraries
[Dart](https://github.com/dart-lang/sdk)                                                       | Prior to 1/2025 | Popular web frameworks and libraries
[Django](https://github.com/django/django)                                                     | Prior to 1/2025 | Popular web frameworks and libraries
[Dojo Toolkit](https://dojotoolkit.org/)                                                       | Prior to 1/2025 | Popular web frameworks and libraries
[Ember](https://github.com/emberjs/ember.js)                                                   | Prior to 1/2025 | Popular web frameworks and libraries
[GWT](https://github.com/gwtproject/gwt)                                                       | Prior to 1/2025 | Popular web frameworks and libraries
[Go](https://github.com/golang/go)                                                             | Prior to 1/2025 | Popular web frameworks and libraries
[Jinja](https://github.com/pallets/jinja)                                                      | Prior to 1/2025 | Popular web frameworks and libraries
[Werkzeug](https://github.com/pallets/werkzeug)                                                | Prior to 1/2025 | Popular web frameworks and libraries
[Flask](https://github.com/pallets/flask)                                                      | Prior to 1/2025 | Popular web frameworks and libraries
[jQuery](https://github.com/jquery/jquery)                                                     | Prior to 1/2025 | Popular web frameworks and libraries
[Knockout](https://github.com/knockout/knockout)                                               | Prior to 1/2025 | Popular web frameworks and libraries
[Polymer](https://github.com/Polymer/polymer)                                                  | Prior to 1/2025 | Popular web frameworks and libraries
[Struts](https://struts.apache.org/index.html)                                                 | Prior to 1/2025 | Popular web frameworks and libraries
[Wicket](https://github.com/apache/wicket)                                                     | Prior to 1/2025 | Popular web frameworks and libraries
[CiviForm](https://github.com/civiform/civiform)                                               | Prior to 1/2025 | Public-interest open source applications supported by Google.org
[Linux kernel](https://github.com/torvalds/linux)                                              | Prior to 1/2025 | Security-critical, commonly used components of the Linux kernel (including KVM)
[liburing](https://github.com/axboe/liburing)                                                  | 1/2025          | Security-critical, commonly used components of the Linux kernel (including KVM)
[libcap](https://git.kernel.org/pub/scm/libs/libcap/libcap.git/)                               | 1/2025          | Security-critical, commonly used components of the Linux kernel (including KVM)
[yum](http://yum.baseurl.org/)                                                                 | Prior to 1/2025 | Security-relevant bits of common package managers
[apt](https://salsa.debian.org/apt-team/apt)                                                   | Prior to 1/2025 | Security-relevant bits of common package managers
[pip](https://github.com/pypa/pip)                                                             | Prior to 1/2025 | Security-relevant bits of common package managers
[npm](https://github.com/npm/cli)                                                              | Prior to 1/2025 | Security-relevant bits of common package managers
[GCC](https://gcc.gnu.org/)                                                                    | Prior to 1/2025 | Toolchain security improvements
[binutils](https://www.gnu.org/software/binutils/)                                             | Prior to 1/2025 | Toolchain security improvements
[llvm](https://llvm.org/)                                                                      | Prior to 1/2025 | Toolchain security improvements
[bzip2](https://gitlab.com/bzip2/bzip2/)                                                       | Prior to 1/2025 | Widespread decompression libraries
[tar](https://www.gnu.org/software/tar/)                                                       | Prior to 1/2025 | Widespread decompression libraries
[gzip](https://www.gnu.org/software/gzip/)                                                     | Prior to 1/2025 | Widespread decompression libraries
[cpio](https://www.gnu.org/software/cpio/)                                                     | Prior to 1/2025 | Widespread decompression libraries
[xz](https://github.com/tukaani-project/xz)                                                    | Prior to 1/2025 | Widespread decompression libraries
[7z](https://www.7-zip.org/)                                                                   | Prior to 1/2025 | Widespread decompression libraries
[p7zip](https://p7zip.sourceforge.net/)                                                        | Prior to 1/2025 | Widespread decompression libraries
[ncompress](https://vapier.github.io/ncompress/)                                               | Prior to 1/2025 | Widespread decompression libraries
[lzo](https://www.oberhumer.com/opensource/lzo/)                                               | Prior to 1/2025 | Widespread decompression libraries
[zstdlib](https://github.com/facebook/zstd)                                                    | 1/2025          | Widespread decompression libraries
[bz2lib](https://sourceware.org/git/bzip2.git)                                                 | 1/2025          | Widespread decompression libraries

Also, any patches in any open-source project that fix a **security vulnerability
reported by Google** (such as from 
[Project Zero](https://googleprojectzero.blogspot.com/)) will be treated as
Tier 1. When submitting, please include a link or reference ID for the
vulnerability report.
