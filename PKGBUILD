pkgname=ksystemstats
pkgver=6.5.0
pkgrel=1
pkgdesc="A plugin based system monitoring daemon"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'kcoreaddons'
    'kcrash'
    'ki18n'
    'kio'
    'libksysguard'
    'lm-sensors'
    'qt6-qtbase'
    'solid'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'libnl'
    'networkmanager-qt'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(c0d6d8902f1a4507dc955d28c21bd0847250c1bfa4a1f030adee60b2496360ea)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
