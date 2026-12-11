OPTS="--enable-fhs                    \
      $SAMBA4                         \
      $OPTS"                          &&

if [[ "$SAMBA4_BRANCH"  ==  "scm" ]]; then
  cd  $SOURCE_DIRECTORY/source4  &&
  make_single
fi &&
# Too stupid to find libxcrypt.
CFLAGS="$CFLAGS $(pkg-config --cflags libcrypt)" &&
LDFLAGS="$LDFLAGS $(pkg-config --libs libcrypt)" &&
default_build  &&
make_normal
