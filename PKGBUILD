pkgname=wavpack
pkgver=5.8.1
pkgrel=1
pkgdesc="Audio compression format with lossless, lossy and hybrid compression modes"
arch=('x86_64')
url="https://www.wavpack.com/"
license=('BSD-3-Clause')
depends=('glibc')
source=(https://github.com/dbry/WavPack/releases/download/$pkgver/$pkgname-$pkgver.tar.xz)
sha256sums=(7322775498602c8850afcfc1ae38f99df4cbcd51386e873d6b0f8047e55c0c26)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-asm
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
