# Sources

Get the sources of mikron_node:

    git clone https://github.com/mikroncoin/mikron_node.git
    
    cd mikron_node
    
    git submodule init
    
    git submodule update

# Prerequisites

Required libraries:

* **Boost** -- Popular C++ library.
* **QT** -- Optional, needed for the development wallet with GUI.  Cross-platform UI widget library.
* **OpenSSL** -- Optional, needed for the secure RPC option.

Required build tools:

* **CMake**
* (macOS) XCode >= 7.3
* (*nix) Clang >= 3.5 or GCC >= 5
* (Windows) Visual Studio 2015
* (Windows) NSIS package builder

# Boost

Boost 1.66 is needed, source installation.

## Option 1

* Download Boost 1.66 from here:   https://www.boost.org/users/history/version_1_66_0.html
* Inside [boost.src]
* Run ./bootstrap.sh
* Run ./b2 --prefix=[boost] --build-dir=[boost.build] link=static install
* (Windows) An additional b2 option for static MSVC linking: runtime-link=static (and for debug: runtime-debugging=on variant=debug)
* (Windows) An additional b2 option for x64 builds: address-model=64

## Option 2	

* Inside mikron_node directory
* Run sh ci/bootstrap_boost.sh
* This will build Boost at /usr/local/boost/
* That's it!

CMake flag is needed in the form: -DBOOST_ROOT=c:\dir\boost.src\[boost]

On Windows, also needed:  -DBoost_USE_STATIC_RUNTIME=ON

# QT

* Qt is needed for the wallet, but not for the node
* Version 5.x, open source edition is needed.
* Install Qt package, Download it from here: https://www.qt.io/download
* Ubuntu:

    sudo apt-get install qtbase5-dev
    
    sudo apt-get install libqt5x11extras5

CMake flag is needed in the form: -DQt5_DIR=c:\Qt\5.11.1\msvc2015_64\lib\cmake\Qt5

# OpenSSL

* OpenSSL is needed only if secure RPC is used
* Min. OpenSSL 1.0 is needed 
* (Windows) Download from here  https://www.openssl.org/community/binaries.html

CMAke flag if needed in the form: -DOPENSSL_ROOT_DIR="c:\path\OpenSSL-Win64" -DRAIBLOCKS_SECURE_RPC=ON

_Note on linking:_
"c:\Program Files (x86)\OpenSSL-Win32\lib\VC\static\libssl32MT.lib"
"c:\Program Files (x86)\OpenSSL-Win32\lib\VC\static\libcrypto32MT.lib"
crypt32.lib

# CMake variables (cmake -DVARNAME=VARVALUE)

* CMAKE_BUILD_TYPE Release (default) or Debug
* ACTIVE_NETWORK rai_live_network (default), or rai_beta_network, or rai_test_network
* RAIBLOCKS_GUI ON (to build GUI wallet)
* BOOST_ROOT -- see above
* Qt5_DIR -- see above
* SSL support for secure RPC: RAIBLOCKS_SECURE_RPC=ON.  OPENSSL_ROOT_DIR also needed, see above.
* ENABLE_AVX2 ON, optional PERMUTE_WITH_GATHER ON, optional PERMUTE_WITH_SHUFFLES ON (for CPU with AXV2 support, choose fastest method for your CPU with https://github.com/sneves/blake2-avx2/)
* CRYPTOPP_CUSTOM ON (more conservative building of Crypto++ for wider range of systems)
* BOOST_CUSTOM ON (use bundled FindBoost.cmake for boost 1.66 on Windows commit 8fd47b20dca0c9fc82c5c4d240432503d6fb11a4+)
* RAIBLOCKS_SIMD_OPTIMIZATIONS OFF (Enable CPU-specific SIMD optimization: SSE/AVX or NEON, e.g.)

# Build RaiBlocks

* Generate with cmake then build with your compiler
* (*nix) to build node without GUI execute: make mikron_node
* (*nix) to build wallet with GUI execute: make mikron_dwallet
	
# Building a package

* (macOS) cpack -G "DragNDrop"
* (Windows) cpack -G "NSIS"
* (*nix) cpack -G "TBZ2"

# Testing, Testnet

* In order to run the tests, the corresponding CMake variable must be set: -D RAIBLOCKS_TEST=ON.
* With this variable set, make will also build test files, and will produce core_test and slow_test binaries, which can be executed like ./core_test.
* To run a node on the test network, set CMake variable: -DACTIVE_NETWORK=rai_test_network

# Betanet

To run a node on the beta network, set CMake variable: -DACTIVE_NETWORK=rai_beta_network

# Sample CMake build commands

* (Win64 Betanet Release)
    cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIB=ON -DBUILD_SHARED_LIB=ON -G "Visual Studio 14 2015 Win64" -DRAIBLOCKS_GUI=ON -DBOOST_ROOT=c:\path\boost.src\[boost] -DIPHLPAPI_LIBRARY="c:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64\IPHlpApi.Lib" -DWINSOCK2_LIBRARY="c:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64\WS2_32.Lib" -DQt5_DIR=c:\Qt\5.11.1\msvc2015_64\lib\cmake\Qt5 -DACTIVE_NETWORK=rai_beta_network -DRAIBLOCKS_SIMD_OPTIMIZATIONS=ON -DCRYPTOPP_GENERATE_X64_MASM=ON -DCRYPTOPP_BOOL_SSE2_ASM_AVAILABLE=ON -DENABLE_AVX2=ON .

* (Win64 Tests+Testnet Debug)
    cmake -DCMAKE_BUILD_TYPE=Debug -DRAIBLOCKS_TEST=ON -DBUILD_SHARED_LIB=ON -DBUILD_SHARED_LIB=ON -G "Visual Studio 14 2015 Win64" -DRAIBLOCKS_GUI=ON -DBOOST_ROOT=c:\path\boost.src\[boost] -DIPHLPAPI_LIBRARY="c:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64\IPHlpApi.Lib" -DWINSOCK2_LIBRARY="c:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64\WS2_32.Lib" -DQt5_DIR=c:\Qt\5.11.1\msvc2015_64\lib\cmake\Qt5 -DACTIVE_NETWORK=rai_test_network -Dgtest_force_shared_crt=ON -DRAIBLOCKS_SIMD_OPTIMIZATIONS=ON -DCRYPTOPP_GENERATE_X64_MASM=ON -DCRYPTOPP_BOOL_SSE2_ASM_AVAILABLE=ON -DENABLE_AVX2=ON .

* (Linux Betanet Release)
    cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIB=ON -DBUILD_SHARED_LIB=ON -DRAIBLOCKS_GUI=ON -DBOOST_ROOT=/path/boost_1_66_0/[boost] -DACTIVE_NETWORK=rai_beta_network -DRAIBLOCKS_SIMD_OPTIMIZATIONS=ON .

