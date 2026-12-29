# Maintainer: 3d78 <nalazx7vk@gmail.com>
# Packaging for the official TeraBox Linux .deb on Arch Linux and derivatives.
# TeraBox is proprietary software by Flextech/Baidu; this PKGBUILD only
# packages the upstream .deb without redistributing the application.

pkgname='terabox-bin'
_pkgname='TeraBox'
pkgver='1.49.5'
pkgrel='1'
pkgdesc='Baidu netdisc international version (TeraBox cloud storage)'
arch=('x86_64')
license=('custom')
url='https://www.terabox.com/'

# Runtime libraries actually needed by the bundled Electron app.
# Upstream AUR PKGBUILD also lists gtkmm (GTK2) and nodejs; neither is
# needed at runtime (verified with ldd on every bundled binary/.so).
depends=('gtkmm3' 'nspr' 'nss' 'alsa-lib')
optdepends=('libappindicator-gtk3: system tray icon support')

source=("https://data.nephobox.com/issue/terabox/Linux/${pkgver}/TeraBox_${pkgver}_amd64.deb")
sha256sums=('79c659ece937f9b04cb4a93b666ff975f8e9737615ee659724cca949e012bdfb')
options=(!strip)

prepare() {
    # makepkg extracts the .deb (ar archive) members automatically:
    # debian-binary, control.tar.gz, data.tar.bz2
    bsdtar -xpf 'data.tar.bz2'
}

package() {
    cd "${srcdir}"

    # Application payload (/opt/TeraBox) + desktop entry + icon (/usr/share/...)
    install -dm755 "${pkgdir}/opt"
    mv "usr" "${pkgdir}/"
    mv "opt/${_pkgname}" "${pkgdir}/opt/"

    install -dm755 "${pkgdir}/usr/share/licenses/${pkgname}"

    # Permissions
    chmod 644 "${pkgdir}/opt/${_pkgname}/"*.so
    find "${pkgdir}" -type d -exec chmod 755 {} \;

    # License files
    ln -s "/opt/${_pkgname}/LICENSE.electron.txt" \
        "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.electron.txt"
    ln -s "/opt/${_pkgname}/LICENSES.chromium.html" \
        "${pkgdir}/usr/share/licenses/${pkgname}/LICENSES.chromium.html"
}
