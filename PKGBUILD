pkgname=openucx
pkgver=1.19.0
pkgrel=1
pkgdesc="Communication framework for data-centric and high-performance applications"
arch=('x86_64')
url="https://openucx.org/"
license=('BSD-3-Clause')
depends=(
    'binutils'
    'gcc-libs'
    'glibc'
    'zlib'
    'zstd'
)
makedepends=('cuda')
source=(https://github.com/openucx/ucx/archive/v${pkgver}/ucx-${pkgver}.tar.gz)
sha256sums=(86ee5905a22e88f93408b08589d7a9ad5c49988b29e101f87fc712c6d9fc67f2)

prepare() {
    cd ucx-${pkgver}

    ./autogen.sh
}

build() {
    cd ucx-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --with-cuda=/usr/lib64/cuda
        --with-verbs
        --with-rc
        --with-ud
        --with-dc
        --with-mlx5-dv
        --enable-mt
        ${configure_options}
    )

    # NOTE: upstream suggests running ./contrib/configure-release instead of
    # ./configure for maximal performance, but it contains options that would
    # make debugging much harder
    ./configure "${configure_args[@]}"

    make V=1
}

package() {
    cd ucx-${pkgver}

    # this uses malloc_usable_size, which is incompatible with fortification level 3
    export CFLAGS="${CFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"
    export CXXFLAGS="${CXXFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"

    make DESTDIR=${pkgdir} install
}
