## Framework

You can build an [Universal Binary][ub] framework with Mac OS X 10.4 as the deployment target using the following commands:

```console
$ cmake -DBUILD_FRAMEWORK=ON \ 
  -DCMAKE_OSX_ARCHITECTURES="ppc;i368;x86_64" \
  -DCMAKE_OSX_DEPLOYMENT_TARGET=10.4
$ make
$ make install
```

[ub]: http://en.wikipedia.org/wiki/Universal_binary