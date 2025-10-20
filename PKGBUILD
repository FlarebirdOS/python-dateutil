pkgname=python-dateutil
pkgver=2.9.0
pkgrel=1
pkgdesc="Provides powerful extensions to the standard datetime module"
arch=('x86_64')
url="https://github.com/dateutil/dateutil"
license=(
    'BSD-3-Clause'
    'Apache-2.0'
)
depends=('python-six')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools-scm'
    'python-wheel'
)
source=(https://files.pythonhosted.org/packages/source/p/python-dateutil/${pkgname}-${pkgver}.tar.gz)
sha256sums=(78e73e19c63f5b20ffa567001531680d939dc042bf7850431877645523c66709)

build() {
    cd ${pkgname}-${pkgver}

    python3 -m build -wn
}

package() {
    cd ${pkgname}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl

    # HACK: package_date is not installed via PEP517 while it should
    # https://github.com/dateutil/dateutil/blob/1ae807774053c071acc9e7d3d27778fba0a7773e/setup.cfg#L52
    local python_version=$(python3 -c 'import sys; print(".".join(map(str, sys.version_info[:2])))')

    install -Dm0644 -t ${pkgdir}/usr/lib64/python${python_version}/site-packages/dateutil/zoneinfo/ src/dateutil/zoneinfo/dateutil-zoneinfo.tar.gz
}
