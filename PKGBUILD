pkgname=btrfs-progs
pkgver=6.16
pkgrel=1
pkgdesc="Btrfs filesystem utilities"
arch=('x86_64')
url="https://btrfs.readthedocs.io"
license=('GPL-2.0-only')
depends=(
    'glibc'
    'libgcrypt'
    'lzo'
    'systemd-libs'
    'util-linux-libs'
    'zlib'
    'zstd'
)
makedepends=(
    'e2fsprogs'
    'python'
    'python-asciidoc'
    'python-setuptools'
    'python-sphinx'
    'python-sphinx_rtd_theme'
    'systemd'
    'xmlto'
)
source=(https://www.kernel.org/pub/linux/kernel/people/kdave/${pkgname}/${pkgname}-v${pkgver}.tar.xz
    btrfs-scrub@.service
    btrfs-scrub@.timer)
sha256sums=(31a930f8737c2618a824ad4bd1fdd83f54103e0eaa15aaadc484ffae33466fc5
    eaa7af92d28bfa8940bb551560fd7be777f9f175292eaa72b5f6ef00fb240252
    9a0b6cc23f7bd97b83b6c38dd2b4e4373fead8bd3ccfb82a47c72971e9d6f8ad)

build() {
    cd ${pkgname}-v${pkgver}

    local configure_args=(
        --disable-static
        --enable-documentation
        --with-crypto=libgcrypt
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-v${pkgver}

    make DESTDIR=${pkgdir} install install_python

    # install bash completion (FS#44618)
    install -Dm644 btrfs-completion ${pkgdir}/usr/share/bash-completion/completions/btrfs

    # install scrub service/timer
    install -Dm644 ${srcdir}/btrfs-scrub@.service ${pkgdir}/usr/lib/systemd/system/btrfs-scrub@.service
    install -Dm644 ${srcdir}/btrfs-scrub@.timer ${pkgdir}/usr/lib/systemd/system/btrfs-scrub@.timer
}
