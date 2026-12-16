# Building boinctui from source on Debian or Ubuntu

## Prerequisites

Install Git, the build tools and the development libraries.

```sh
sudo apt update && sudo apt install \
  git build-essential autoconf automake \
  libncurses-dev libexpat1-dev libssl-dev
```

## Build and check the executable

```sh
git clone https://github.com/suleman1971/boinctui.git
cd boinctui
autoreconf -fi
./configure --without-gnutls
make
./boinctui --help
```

The checkout includes `configure.in` and `Makefile.in`. Run `autoreconf -fi`
to generate `configure` and supply missing files such as `config.guess` and
`config.sub`. A warning about the name `configure.in` is expected with
recent Autoconf versions.

The `--without-gnutls` option selects OpenSSL (`libssl-dev`), as in
`debian/rules`. This avoids the need for `gnutls-openssl`.

## Optional installation for your user

From the same directory, install the executable and manual page under
`$HOME/.local`. These commands replace any existing copies at those paths.
They avoid the current `make install` rule, which can put the manual page
in `/man/man1` even with a custom prefix.

```sh
install -Dm755 boinctui "$HOME/.local/bin/boinctui"
install -Dm644 boinctui.1 "$HOME/.local/share/man/man1/boinctui.1"
"$HOME/.local/bin/boinctui" --help
```

If `$HOME/.local/bin` is on your `PATH`, you can run `boinctui` by name.
