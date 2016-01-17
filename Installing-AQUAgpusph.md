Installation instructions: http://canal.etsin.upm.es/aquagpusph/wiki/index.php/Install

Notes:

* Installing `ocl-icd-opencl-dev` will try to remove ` nvidia-libopencl1-331 nvidia-libopencl1-340 nvidia-opencl-dev`, so **don't** install it (see [Make-OpenCL-work](Make-OpenCL-work)).
* Missing packages: `python-vtk`, `libvtk-java` (the latter just to avoid warnings).

There's some bug in FindPython.cmake so I had to explicitely set the `PYTHON_EXECUTABLE`:

```bash
# build.sh
PREFIX=/usr
CMAKE_OPTIONS=

cmake $CMAKE_OPTIONS \
    -DAQUAGPUSPH_3D=ON \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$PREFIX \
    -DPYTHON_EXECUTABLE=/usr/bin/python \
    .

make
```
```