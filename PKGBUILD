# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-gestures-linux
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS gestures daemon for Linux'
arch=('x86_64')
url='https://github.com/neo-lacros/cros-gestures-linux'
license=('BSD-3-Clause')
depends=('cros-gestures' 'cros-libevdev' 'gcc-libs' 'glibc')
makedepends=('clang' 'git' 'make')
source=(
  'LICENSE'
  "cros-gestures-linux::git+https://github.com/neo-lacros/cros-gestures-linux.git#tag=v${pkgver}"
)
sha256sums=('d20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
            'SKIP')

prepare() {
    rm -rf "${srcdir}/work"
    mkdir -p "${srcdir}/work"
    cp -a "${srcdir}/cros-gestures-linux/." "${srcdir}/work/"
}

build() {
    cd "${srcdir}/work"
    make -j"$(nproc)" CC=clang CXX=clang++
}

package() {
    cd "${srcdir}/work"
    install -Dm755 cros-gestures-linux "${pkgdir}/usr/bin/cros-gestures-linux"
    install -Dm644 cros-gestures-linux.service "${pkgdir}/usr/lib/systemd/system/cros-gestures-linux.service"
    install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
