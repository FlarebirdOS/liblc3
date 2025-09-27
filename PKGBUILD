pkgname=liblc3
pkgver=1.1.3
pkgrel=1
pkgdesc="Low Complexity Communication Codec library and tools"
arch=('x86_64')
url="https://github.com/google/liblc3"
license=('Apache-2.0')
depends=('glibc')
makedepends=(
    'git'
    'meson'
    'python'
)
source=(git+ssh://git@github.com/google/liblc3#tag=v${pkgver})
sha256sums=(bcefc8f630ae60c0a078ef06ce21f6858de2acc48972fa2ac95823e839062fd3)

build() {
    cd ${pkgname}

    local meson_args=(
        -D python=true
        -D tools=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
