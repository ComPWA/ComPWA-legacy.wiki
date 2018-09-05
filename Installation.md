# Prerequisites
ComPWA is supposed to run on most modern unix systems (including MacOS). It is required that the following packages are installed:
* git (for easier updates and if you want to contribute)
* cmake ( > 3.3 )
* gcc (> 5.0) or clang
* [Boost](http://www.boost.org/users/download/), version >= 1.54
* [GSL](https://www.gnu.org/software/gsl/)
* [ROOT](http://root.cern.ch/drupal/content/downloading-root) (almost optional), version 5.34, 6.08
* [Minuit2](http://seal.web.cern.ch/seal/snapshot/work-packages/mathlibs/minuit/) (optional), version 5.34, 6.08
* [Geneva](https://launchpad.net/geneva/+download) (optional), version 1.8.0

In case that some dependencies are not met on your system use your package manager to install them or use the manual procedures described below. For MacOS you can use e.g. [MacPorts](https://www.macports.org) as package manager.
You can also try to use different (newer) versions than the ones stated above, however those are not tested.

In order to install all dependencies it is probably also useful to have a look on the [installation instructions file](https://github.com/ComPWA/ComPWA/blob/master/.travis.yml) for TravisCI.

### Manual installation of dependencies
* **Boost**: to install Boost follow [these](http://www.boost.org/doc/libs/1_54_0/more/getting_started/unix-variants.html#easy-build-and-install) instructions. The <code>--prefix=path/to/installation/prefix</code> option is useful as you can use the same path to point ComPWA to this specific Boost installation.<br />

* **ROOT**: to install Root follow [these](http://root.cern.ch/drupal/content/installing-root-source) instructions.

* **Minuit2** is included in most ROOT installations. In case you want to install a stand-alone version follow [these](http://seal.web.cern.ch/seal/snapshot/work-packages/mathlibs/minuit/gettingStarted/autoconf.html) instructions. In addition you should use <code>./configure --prefix=/your/minuit2/installation/path</code> followed by <code>make install</code> to specify an installation directory which ComPWA later needs to find the library and to install all needed files to this location.

* **Geneva**: to install Geneva follow [these](http://www.gemfony.eu/index.php?id=genevainstallation) instructions. The <code>DCMAKE_INSTALL_PREFIX="/where/the/library/goes"</code> option is useful as you can use the same path to point ComPWA to this specific Geneva installation:
    * Extract Geneva in a folder of your choice, lets call it "YOUR_GENEVA_PATH"
    * Go to <code>YOUR_GENEVA_PATH/build</code>
    * Execute <code>mkdir install</code>
    * Execute <code>cmake ../ -DCMAKE_INSTALL_PREFIX="YOUR_GENEVA_PATH/build/install"</code>
    * Execute <code>make</code>
    * Execute <code>make install</code>
    * Execute <code>cp install/CMakeModules/FindGeneva.cmake YOUR_COMPWA_PATH/cmake/Modules/</code>
    * Before compiling ComPWA, execute <code>export GENEVA_ROOT=YOUR_GENEVA_PATH/build/install</code>
    * Note for Fedora 25: The Geneva tests are build by default but might have trouble finding the boost test libraries of the Fedora boost package. A workaround is to disable them within `YOUR_GENEVA_PATH/CMakeModules/CommonGenevaBuild.cmake, line 55` (replace the line with <code>SET( GENEVA_BUILD_TESTS FALSE )</code>.
    * Alternatively you can follow the instructions from the Geneva [manual](http://www.gemfony.eu/fileadmin/documentation/geneva-manual.pdf):
        * Go to <code>/your/geneva/source/path/build</code>
        * <code>cp ../scripts/genevaConfig.gcfg </code>
        * Modify <code>./genevaConfig.gcfg</code> to fit your needs.
        * <code>../scripts/prepareBuild.sh ./genevaConfig.gcfg</code>

# ComPWA installation
## Getting ComPWA
To get the most recent version of the ComPWA framework clone its GitHub repository:
```shell
git clone git@github.com:ComPWA/ComPWA <COMPWA_SOURCE_PATH>
```
this will clone the repository to the subfolder <code><COMPWA_SOURCE_PATH></code> within the current directory.


## <a name="build"></a>Building ComPWA
ComPWA uses `cmake` as build system. The usual steps to build all libraries and the test executable are the following:
  * Create and enter a build folder (preferably not the ComPWA source folder)
    ```shell
    mkdir build
    cd build
    ```
  * Set your compiler if you do not use the system default compiler
    ``` 
    export CC=<path_to_your_compiler> 
    export CXX=<path_to_your_compiler>
    ```
  * Build the project. You can add `-DCMAKE_INSTALL_PREFIX=<install_path>` to specify an install location.
    ```shell
    cmake ../<COMPWA_SOURCE_PATH> 
    make
    make install (optional)
    ```
  * Afterwards you should find a set of shared libraries in <code><install_path>/lib/</code> and executables in <code><install_path>/bin/</code>.

  * You can build and run the test suite via:
    ```shell
    make test 
    ctest
    ```
  * You can also use cmake to create a preconfigured project for an IDE (e.g. [eclipse](https://www.eclipse.org)):
    ```shell
    cmake -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_CXX_COMPILER_ARG1=-std=c++14 ../<COMPWA_SOURCE_PATH>
    ```

## Installation via Docker
A [Dockerfile](https://github.com/ComPWA/ComPWA/blob/master/Dockerfile) for ComPWA is provided. You can use it to build an [docker](https://www.docker.com) image to run ComPWA. Using such an image ComPWA should run on [all systems that are supported by docker](https://docs.docker.com/engine/installation/) including several (commercial) cloud computing services. If you are new to docker you can have a look on [this](https://prakhar.me/docker-curriculum/) tutorial.


## System specific notes
### HimsterII / Mogon II
You can load the required modules via:
```
module load devel/CMake/3.9.5
module load toolchain/foss/2017a
module load devel/Boost/1.65.1-foss-2017a
module load numlib/GSL/2.4-foss-2017a
module load ROOT/v6.12-foss-2017a-python3
export CC=/cluster/easybuild/broadwell/software/compiler/GCCcore/6.3.0/bin/gcc
export CXX=/cluster/easybuild/broadwell/software/compiler/GCCcore/6.3.0/bin/g++
```
Now follow [the build instructions](#build).


# Running Example Applications
You can have a look on the following example applications:
## DalitzAnalysis_D0KsKK
Example analysis of a Dalitz plot analysis of the decay D<sup>0</sup> = K<sup>0</sup><sub>S</sub>K<sup>-</sup>K<sup>+</sup>.
The application is build automatically when calling <code>make</code> (for building only this application and its dependencies call <code>make DalitzFitD03K</code>). 
Example files for configuration and amplitude model are located in <code>[Examples/DalitzAnalysis_D0KsKK/](https://github.com/ComPWA/ComPWA/tree/master/Examples/DalitzAnalysis_D0KsKK)</code>. Copy them to a directory outside the ComPWA source directory and run <code><COMPWA_BUILD_PATH>/bin/DalitzFitD03K</code> from that directory.
According to the model file a data sample is generated and the same model is fitted afterwards to that sample. Various plot are generated and saved to <code>pwa.root</code> and <code>pwa-invmass.pdf</code>.
An [python example](https://github.com/ComPWA/ComPWA/blob/master/Examples/DalitzAnalysis_D0KsKK/dalitzfit.py) with roughly the same functionality is also available.

# Troubleshooting