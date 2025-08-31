pkgname=re2c
pkgver=4.3
pkgrel=1
pkgdesc="A tool for generating C-based recognizers from regular expressions"
arch=('x86_64')
url="https://re2c.org"
license=('Public-Domain')
depends=('gcc-libs')
makedepends=(
    'cmake'
    'python'
)
source=(https://github.com/skvadrik/re2c/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(51e88d6d6b6ab03eb7970276aca7e0db4f8e29c958b84b561d2fdcb8351c7150)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
