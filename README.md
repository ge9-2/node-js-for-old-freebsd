# Node.js binary for old FreeBSD
For FreeBSD >= 10.3
# Build
Currently, binaries are built manually with commandline like this:
```
AVX_FLAGS="-DSIMDUTF_IMPLEMENTATION_ICELAKE=0 -DSIMDJSON_IMPLEMENTATION_ICELAKE=0"
env \
CC="zigwrap cc -g0 -O2 -target x86_64-freebsd.10.3 $AVX_FLAGS --sysroot=/fbsd/10.3" \
CXX="zigwrap c++ -g0 -O2 -target x86_64-freebsd.10.3 $AVX_FLAGS --sysroot=/fbsd/10.3" \
./configure --ninja
ZIGWRAP_SHIMS="malloc_h-freebsd" gmake -j16
DEST=/dest
gmake install DESTDIR=$DEST
strip $DEST/usr/local/bin/node
```
`zigwrap` comes from https://github.com/ge9/zig-wrap-libc-compat.
