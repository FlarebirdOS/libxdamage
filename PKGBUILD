pkgname=libxdamage
pkgver=1.1.6
pkgrel=1
pkgdesc="X11 damaged region extension library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('HPND-sell-variant')
depends=(
    'glibc'
    'libx11'
    'libxfixes'
    'xorgproto'
)
source=(https://www.x.org/pub/individual/lib/libXdamage-${pkgver}.tar.xz)
sha256sums=(52733c1f5262fca35f64e7d5060c6fcd81a880ba8e1e65c9621cf0727afb5d11)

build() {
    cd libXdamage-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXdamage-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXdamage-${pkgver}

    make DESTDIR=${pkgdir} install
}

