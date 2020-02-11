Pre-configured platforms are platforms where all of the dependencies for building available UFS applications are available. That means bundled (NCEPLIBS) and third-party (NCEP-external) libraries are both present. The UFS Medium-Range Weather Application is the only one that has been publicly released.

**Pre-Configured Platforms:**

| System    | System Documentation                                         |
| --------- | ------------------------------------------------------------ |
| Cheyenne  | https://www2.cisl.ucar.edu/resources/computational-systems/cheyenne |
| Stampede2 | https://www.tacc.utexas.edu/systems/stampede2                |
| Hera      | https://heradocs.rdhpcs.noaa.gov/wiki/index.php              |
| WCOSS     | Operational platform with limited access.                    |

**Supported Platforms:**

Supported platforms are those where the libraries NCEPLIBS and NCEPLIBS-external are expected to install successfully. These are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers.