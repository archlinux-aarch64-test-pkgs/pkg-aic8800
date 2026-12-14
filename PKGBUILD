# Upstream: https://github.com/radxa-pkg/aic8800

pkgbase=aic8800
pkgname=('aic8800-firmware' 'aic8800-usb-dkms')
# Upstream tags look like 5.0+git20260123.5f7be68d-12; the hyphen before the
# Debian revision is not allowed in pkgver, so it becomes an underscore.
pkgver=5.0+git20260123.5f7be68d_12
pkgrel=1
pkgdesc='Aicsemi AIC8800 Wi-Fi and Bluetooth'
arch=('any')
url='https://github.com/radxa-pkg/aic8800'
license=('GPL-2.0-only')
makedepends=('git')
options=('!strip' '!debug')
source=("${pkgbase}::git+${url}.git#tag=${pkgver/_/-}")
sha256sums=('SKIP')

prepare() {
    cd "$pkgbase"

    # These two files have CRLF line endings, but the patches are written
    # against LF. Upstream converts them before its own build as well.
    sed -i 's/\r$//' \
        src/USB/driver_fw/drivers/aic8800/aic_load_fw/aicbluetooth.c \
        src/USB/driver_fw/drivers/aic8800/aic_load_fw/aic_bluetooth_main.c

    local patch
    while read -r patch; do
        [[ -z "$patch" || "$patch" == '#'* ]] && continue
        echo "Applying $patch..."
        patch -Np1 -i "debian/patches/$patch"
    done < debian/patches/series
}

package_aic8800-firmware() {
    pkgdesc='Firmware for Aicsemi AIC8800 Wi-Fi and Bluetooth chips'

    cd "$pkgbase"

    # The drivers read these files from /lib/firmware/aic8800_fw/<bus>.
    local bus
    for bus in PCIE SDIO USB; do
        install -dm755 "$pkgdir/usr/lib/firmware/aic8800_fw/$bus"
        cp -r "src/$bus/driver_fw/fw/." "$pkgdir/usr/lib/firmware/aic8800_fw/$bus/"
    done
    find "$pkgdir/usr/lib/firmware" -type d -exec chmod 755 {} +
    find "$pkgdir/usr/lib/firmware" -type f -exec chmod 644 {} +
}

package_aic8800-usb-dkms() {
    pkgdesc='DKMS sources for the Aicsemi AIC8800 USB Wi-Fi and Bluetooth driver'
    depends=('dkms' "aic8800-firmware=$pkgver-$pkgrel")
    conflicts=('aic8800-sdio-dkms' 'aic8800-pcie-dkms')

    cd "$pkgbase"

    # Keep upstream's USB/driver_fw/drivers layout so its dkms.conf works as is.
    local dest="$pkgdir/usr/src/aic8800-usb-$pkgver"
    install -dm755 "$dest/USB/driver_fw"
    cp -r src/USB/driver_fw/drivers "$dest/USB/driver_fw/"
    find "$dest" \( -name '*.ko' -o -name '*.a' -o -name '*.o' -o -name '*.swp' \
        -o -name '*.orig' -o -name '.gitignore' \) -delete
    find "$dest" -type d -exec chmod 755 {} +
    find "$dest" -type f -exec chmod 644 {} +

    sed "s/#MODULE_VERSION#/$pkgver/" debian/aic8800-usb-dkms.dkms |
        install -Dm644 /dev/stdin "$dest/dkms.conf"
}
