Four levels of support have been defined for UFS applications: pre-configured, configurable, limited-test, and build-only. These levels apply to the following community releases of UFS applications and models:

- [UFS Medium-Range Weather Application](https://github.com/ufs-community/ufs-mrweather-app/wiki)
- [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki)

The platforms and compilers that fall into each category are listed below. TODO: THIS NEEDS TO BE FILLED IN BETTER BELOW.

NOTE: All testing has been done using Intel 18+ or Gnu 8+ compilers
## Support Level 1: Pre-Configured Platforms

Pre-configured platforms are platforms where all of the required libraries for building community releases of UFS models and applications are available in a central place. That means bundled libraries (NCEPLIBS) and third-party libraries (NCEP-external) have both been built. Applications and models are expected to build and run out of the box.

| System    | Compilers used |System Documentation                                         |
| --------- | ---------------|--------------------------------------------- |
| Cheyenne  | Intel 18, Gnu 8 | https://www2.cisl.ucar.edu/resources/computational-systems/cheyenne |
| Hera      | Intel 18 | https://heradocs.rdhpcs.noaa.gov/wiki/index.php              |
| Jet       | Intel 18 | https://jetdocs.rdhpcs.noaa.gov/wiki/index.php/Start         |
| Gaea      | Intel 18 | https://gaeadocs.rdhpcs.noaa.gov/wiki/index.php/Welcome_to_Gaeadocs |

## Support Level 2: Configurable Platforms

Configurable platforms are platforms where all of the required libraries for building community releases of UFS models and applications are expected to install successfully, but are not available in a central place (it may be a user directory). Applications and models are expected to build and run once the required libraries are built or located.

| System    | Compilers used | System Documentation                                         |
| --------- | ---------------|--------------------------------------------- |
| Stampede2 | Intel 18 | https://www.tacc.utexas.edu/systems/stampede2                |
| Orion     | Intel 18 | https://oriondocs.rdhpcs.noaa.gov/wiki/index.php/Main_Page   |



## Support Level 3: Limited-Test Platforms

On limited-test platforms, the required libraries build and the model builds, but only limited testing has been done with running the model. Attempt has been made, where possible, to use the application workflow to do the runs. In other cases the model has been run using simple canned data. In general, the platforms here are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers.

## Support Level 4: Build-Only Platforms

On build-only platforms, the required libraries and model build, but there has been no further testing.
