## Framework

You can build an [Universal Binary][ub] framework using the following commands:

```console
$ cmake -DBUILD_FRAMEWORK=ON \ 
  -DCMAKE_OSX_ARCHITECTURES="ppc;i368;x86_64" \
  -DCMAKE_OSX_SYSROOT=/Developer/SDKs/MacOSX10.5.sdk/
$ make
$ make install
```

[ub]: http://en.wikipedia.org/wiki/Universal_binary