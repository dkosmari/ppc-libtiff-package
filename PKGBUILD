_pkgname=tiff
pkgname=ppc-libtiff
pkgver=4.7.1
pkgrel=1
pkgdesc='Tag Image File Format (TIFF) library.'
arch=('any')
url='http://www.simplesystems.org/libtiff/'
license=('BSD', 'LibTIFF')
options=(!buildflags !strip libtool staticlibs)
makedepends=('dkp-toolchain-vars'
             'ppc-libdeflate'
             'ppc-libjpeg-turbo'
             'ppc-liblzma'
             'ppc-libwebp'
             'ppc-libzstd'
             'ppc-zlib')
groups=('ppc-portlibs')
source=("https://download.osgeo.org/libtiff/${_pkgname}-${pkgver}.tar.gz")

build() {
  cd ${srcdir}/${_pkgname}-$pkgver

  source "${DEVKITPRO}/ppcvars.sh"

  ./configure \
    --prefix="${PORTLIBS_PREFIX}" \
    --host=powerpc-eabi \
    --disable-shared \
    --enable-static \
    --disable-tools \
    --disable-tests \
    --disable-contrib \
    --enable-cxx \
    --disable-docs

  make
}

package() {
  cd ${_pkgname}-$pkgver

  make DESTDIR="${pkgdir}" install

  install -Dm 644 LICENSE.md -t "${pkgdir}${PORTLIBS_PREFIX}/licenses/${pkgname}"
}

sha256sums=('f698d94f3103da8ca7438d84e0344e453fe0ba3b7486e04c5bf7a9a3fabe9b69')
