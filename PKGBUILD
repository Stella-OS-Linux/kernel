# StellaOS console kernel for the Ryzen 5 5500 and Radeon RX 550.
pkgbase=linux-stella
pkgname=(linux-stella linux-stella-headers)
pkgver=7.3.5
pkgrel=1
_stella_version=2.0
pkgdesc="StellaOS console kernel ${_stella_version} for AMD Zen 3 and Polaris"
arch=(x86_64)
url='https://github.com/Stella-OS-Linux/kernel'
license=(GPL-2.0-only)
options=('!strip' '!debug' '!lto' '!buildflags')
makedepends=(bc binutils cpio gcc gettext glibc libelf libgcc openssl pahole perl python tar xz zstd)
_tag=cachyos-7.3.5-2
_release="https://github.com/CachyOS/linux/releases/download/$_tag"
_patchrev=664442dd1a913ef8838453828d26ae13b2e7334d
source=("$_release/$_tag.tar.gz"
        "$_release/$_tag.tar.gz.asc"
        "7.3-bore.patch::https://raw.githubusercontent.com/CachyOS/kernel-patches/$_patchrev/7.3/sched/0001-bore-cachy.patch"
        config)
validpgpkeys=(E8B9AA39F054E30E8290D492C3C4820857F654FE)
b2sums=(34499a44a378dd7a330f2fa821ebdef10f477af461e1e40f193a85c188133627c885ddd636693c4ec895c1e22ffe6d0378948ee6c51a6d9a36dca262784f916a
        SKIP
        355a279dea4edf0148cc6499b770bb6d07c55623ea334e6b0db52eba746454d5afafe58bbcf357c9bc53aaa1319a610cd167dba77f6c866835077aed85a2d45c
        252116d158c56c5a9deb954ab222e234fcb11f7de1f43aca9f53309871af5f1f4749c1e9ed977377db2feefcb54ac114c45fcd63091254b52800aecf3353fc0f)

# Kconfig offers generic x86-64 levels and Zen 4. Kbuild accepts an
# explicit GCC tuning target independently of the machine running makepkg.
_kmake() {
    make ARCH=x86_64 CC=gcc HOSTCC=gcc LLVM= KCFLAGS=-march=znver3 "$@"
}

prepare() {
    cd "$_tag"
    patch --batch --fuzz=0 -Np1 < ../7.3-bore.patch
    printf '%s\n' "-$pkgrel-stella" > localversion.10-stella
    cp ../config .config
    _kmake olddefconfig
    local setting
    for setting in SCHED_CLASS_EXT=y SCHED_BORE=y CGROUP_DMEM=y NTSYNC=m \
        DRM_AMDGPU=m DEBUG_INFO_BTF=y DEBUG_INFO_BTF_MODULES=y IA32_EMULATION=y \
        CC_OPTIMIZE_FOR_PERFORMANCE_O3=y BPF_UNPRIV_DEFAULT_OFF=y; do
        grep -Fxq "CONFIG_$setting" .config || { error "Kconfig dropped $setting"; return 1; }
    done
}

build() {
    cd "$_tag"
    export KBUILD_BUILD_HOST=stella KBUILD_BUILD_USER=linux-stella
    export KBUILD_BUILD_TIMESTAMP="$(date -Ru -d "@$SOURCE_DATE_EPOCH")"
    _kmake all
}

package_linux-stella() {
    depends=(coreutils kmod initramfs)
    optdepends=('linux-firmware-amdgpu: Polaris firmware for DRM/KMS'
                'linux-firmware: firmware for network and other peripherals'
                'wireless-regdb: wireless regulatory database'
                'scx-scheds: userspace sched_ext schedulers')
    provides=(NTSYNC-MODULE)
    cd "$_tag"
    local moddir="$pkgdir/usr/lib/modules/$(<include/config/kernel.release)"
    install -Dm644 "$(_kmake -s image_name)" "$moddir/vmlinuz"
    printf '%s\n' "$pkgbase" > "$moddir/pkgbase"
    _kmake INSTALL_MOD_PATH="$pkgdir/usr" INSTALL_MOD_STRIP=1 DEPMOD=true modules_install
    rm "$moddir/build"
}

package_linux-stella-headers() {
    pkgdesc="Headers and scripts for the StellaOS console kernel"
    depends=("linux-stella=$pkgver-$pkgrel" binutils glibc libelf libgcc openssl pahole xxhash zlib zstd)
    provides=(LINUX-HEADERS)
    cd "$_tag"
    local builddir="$pkgdir/usr/lib/modules/$(<include/config/kernel.release)/build"
    srctree="$PWD" SRCARCH=x86 CC=gcc HOSTCC=gcc scripts/package/install-extmod-build "$builddir"
    strip --strip-unneeded "$builddir/tools/objtool/objtool" \
        "$builddir/tools/bpf/resolve_btfids/resolve_btfids"
    install -m644 .config System.map localversion.10-stella "$builddir/"
    # External modules use the base kernel BTF from vmlinux.
    objcopy --strip-debug vmlinux "$builddir/vmlinux"
    mkdir -p "$pkgdir/usr/src"
    ln -sr "$builddir" "$pkgdir/usr/src/$pkgbase"
}
