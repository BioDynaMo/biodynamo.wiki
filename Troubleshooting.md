## Linux installation

### libGL error...

Envountered the following error message right after launch of Paraview (ubuntu 16.10 within virtualbox)
```
libGL error: unable to load driver: swrast_dri.so
libGL error: failed to load driver: swrast
```

Library within the snap should be picked up, but isn't. Following workaround fixes the issue:
```
sudo mv /usr/lib/x86_64-linux-gnu/dri/swrast_dri.so /usr/lib/x86_64-linux-gnu/dri/swrast_dri.so.backup
sudo ln -s /snap/biodynamo/current/usr/lib/x86_64-linux-gnu/dri/swrast_dri.so /usr/lib/x86_64-linux-gnu/dri/swrast_dri.so
```

## ROOT

### undefined reference to `TROOT::...`

If you encounter the following error message while linking, try to compile ROOT from source with the same compiler that you are using to build BioDynaMo.

```
Linking CXX executable runBiodynamoTests
libbiodynamo.so: undefined reference to `TROOT::RegisterModule(char const*, char const**, char const**, char const*, char const*, void (*)(), std::vector<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, int>, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, int> > > const&, char const**)'
collect2: error: ld returned 1 exit status
CMakeFiles/runBiodynamoTests.dir/build.make:204: recipe for target 'runBiodynamoTests' failed
make[2]: *** [runBiodynamoTests] Error 1
CMakeFiles/Makefile2:358: recipe for target 'CMakeFiles/runBiodynamoTests.dir/all' failed
make[1]: *** [CMakeFiles/runBiodynamoTests.dir/all] Error 2
Makefile:116: recipe for target 'all' failed
make: *** [all] Error 2
```

These are the steps tested on ubuntu 15.10 with g++ 5.2.1
```
# outside the BioDynaMo directory
wget https://root.cern.ch/download/root_v6.06.04.source.tar.gz 2> /dev/null
tar zxf root_v6.06.04.source.tar.gz 
cd root-6.06.04/
mkdir buildDir
cd buildDir
sudo apt-get install git dpkg-dev make g++ gcc binutils libx11-dev libxpm-dev libxft-dev libxext-dev libglu1-mesa-dev libftgl-dev graphviz-dev libqt4-dev
cmake ..
cmake --build . -- -jN  # N: number of threads that should be used
```

Before building BioDynaMo, source `thisroot.sh`:
```
. <path_to_root>/root-6.06.04/buildDir/bin/thisroot.sh
```