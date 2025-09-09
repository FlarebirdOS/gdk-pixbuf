pkgname=gdk-pixbuf
pkgver=2.42.12
pkgrel=1
pkgdesc="An image loading library"
arch=('x86_64')
url="https://wiki.gnome.org/Projects/GdkPixbuf"
license=('LGPL-2.0-or-later')
depends=(
    'glib2'
    'glibc'
    'libjpeg-turbo'
    'libpng'
    'libtiff'
    'shared-mime-info'
)
makedepends=(
    'glib2-devel'
    'gobject-introspection'
    'meson'
    'python-docutils'
    'python-gi-docgen'
)
install=${pkgname}.install
source=(https://download.gnome.org/sources/gdk-pixbuf/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz
    gdk-pixbuf-query-loaders.hook)
sha256sums=(b9505b3445b9a7e48ced34760c3bcb73e966df3ac94c95a148cb669ab748e3c7
    30be62f32c1e4ee66299846dcce917566ccfd843f4aeb821a440c71f9b99a11f)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        --wrap-mode=nofallback
        -D builtin_loaders=all
        -D others=enabled
        -D man=true
        -D gtk_doc=true
        -D introspection=enabled
        -D installed_tests=false
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    install -Dt ${pkgdir}/usr/share/libalpm/hooks -m644 ${srcdir}/*.hook
}
