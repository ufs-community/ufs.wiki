Overview
The goal of the policy is to help define and communicate a strategy for maintaining and supporting UFS applications using a variety of platforms and compilers.  The goals and current status are application-specific, i.e., different applications can have different goals. The portability of the UFS code base as a whole is defined as the commonality of the portability of its applications. Similarly, the portability of each UFS application is defined as the commonality of the portability of its components.

Definitions
UFS code base  - The superset of codes used in all UFS applications
UFS applications - End-to-end systems listed at https://ufscommunity.org/#/science/aboutapps (including pre- and post-processing, workflow etc.). Equivalent to the top umbrella repositories.
UFS components - atomic sets of codes (such as FMS, ESMF, FV3, ccpp-physics, ccpp-framework, MOM6, workflow). Equivalent to single repositories.
Policy Description

This policy pertains to the critical branches of the UFS umbrella repositories for each application. In other words, before code is brought into branches/repositories that are in use by the UFS applications, or are authoritative branches from which critical branches pull, it must conform to this policy.

It is understood that the UFS is a community modeling system with components that have their own governance, code management, and portability goals. While the UFS community cannot impose requirements to the component repositories, it can make requests and suggestions. Additionally, there are repositories under more direct control because “we” are the code managers. 

It is recognized that the desirable portability goals differ from the current status.

The group decided on a three-tiered system as described in the following section. 
Tiered System for Platform and Compiler Support
Where possible, generic systems are used instead of actual computer names. For both generic systems and specific computers, specifics of the operating system, compiler, MPI library and the remaining software stack should be provided because regression testing and continuous integration depend heavily on vetted combinations. The list of systems in each tier should be revisited regularly. 

Tier-1:  Computing systems used for operations and significant development efforts. All regression tests must pass on all Tier-1 systems before code changes are merged into the critical branches. For these systems, build configurations are provided. The compilers used in the Tier-1 platforms must conform to the following: 
compiler option template provided
utilized for continuous integration
guaranteed to pass full regression test suite
compilation and execution guaranteed

Tests are run for every commit.

Tier-2:  Computing systems with evidence of utilization within the community. Regression tests may be conducted after the commits. The compilers used in the Tier-2 platforms must at a minimum conform to the following:
compiler option template provided
periodic runs of regression test suite
no guarantee of correctness or reproducibility of results
compilation and execution guaranteed
if compilation/execution are broken because regression tests are run after commits, these must be fixed within a certain timeframe: ideally, broken code is fixed with the following commit, but at the latest four weeks after the offending commit was made (to reduce the number of merge conflicts)

It is envisioned that compilers in this tier are those transitioning up or down from the top tier.  For example, Intel v17 has been downgraded in favor of Intel v18.  Likewise, Intel v19 has been released and is under evaluation for promotion to the top tier. 


Tests are not run for every commit, but should run at least once a month (ideally once a week).
 
Tier-3:  Other computing system types. The compilers used in the Tier 3 platforms must at a minimum conform to the following:
compiler option template provided

There is no guarantee of compilation or correct execution. Compilers in this tier have a small user base or are known to have issues that make it unsuitable for consideration of support.
Roles and Responsibilities
For each of the platforms and compilers in Tier-1 and Tier-2, a team must be designated to ensure compliance with the portability requirements. For Tier-1 systems, the team must run the regression tests prior to any commit that updates the authoritative repositories for the particular application and for any commit that updates the upstream repositories of these. The team is also responsible for maintaining the official regression test baseline on this system and serves as a primary point of contact for user requests on this system. Broken compilation or execution force a halt on planned commits.

For Tier-2 systems, the team must run the regression tests either on a regular schedule (i.e. weekly) or following commits that update the authoritative repositories of the application or their upstream repositories. The regression test baseline must be kept up to date within a certain timeframe, to be defined in this document. Broken compilation or execution need to be addressed by the team in collaboration with the developers and the code managers. The team also serves as primary point of contact for user requests and issues on this system.

Note: primary point of contact does not mean that the respective team has to solve the problem, they can forward as necessary (e.g. to HPC sysadmins, to the developers, …)
Policy Implementation
UFS Weather Forecast Application
Goals for UFS Weather Forecast Application
Tier-1 platforms

Platform
Responsibility for tests
Test coverage
NOAA RDHPC WCOSS Dell P3 with default Intel 18 software stack
EMC
ECM-PROD tests (rt.conf)
NOAA RDHPC WCOSS Cray with default Intel 16 software stack
EMC
ECM-PROD tests (rt.conf)
NOAA RDHPC Gaea with default Intel 16 software stack (bcs of WCOSS Cray Intel 16)
EMC (or GFDL?)
ECM-PROD tests (rt.conf)
NOAA RDHPC Gaea with default Intel18 software stack
EMC (or GFDL?)
ECM-PROD tests (rt.conf)
NOAA RDHPC Hera with default Intel 18 software stack
EMC
ECM-PROD tests (rt.conf)
NOAA RDHPC Jet with default Intel 18 software stack
EMC (or DTC?)
ECM-PROD tests (rt.conf)


Tier-2 platforms

Platform
Responsibility for tests
Test coverage
Orion (Mississippi) with default Intel XYZ software stack
EMC
GMTB-DEV tests (rt_gmtb.conf)
NCAR CISL Cheyenne with GNU 8.3.0  (will migrate to Tier 1 by Dec 2019 for UFS release)
DTC (proposed)
GMTB-DEV tests (rt_gmtb.conf)
NCAR CISL Cheyenne with Intel19/SGI MPI software stack
DTC (proposed)
GMTB-DEV tests (rt_gmtb.conf)
NOAA RDHPCS Hera with GNU 9.1.0 software stack


GMTB-DEV tests (rt_gmtb.conf)
Linux platforms with GNU 9.1.0 compiler and MPICH 3.3.1 MPI library (cloud platforms?)


tbd
Linux platforms with Intel 19 compiler and MVAPICH2 2.3.2 MPI library (cloud platforms?)


tbd
macOS platforms with LLVM clang 8.0.1 + GNU gfortran 8.3.0 compiler and mpich 3.3.1 MPI library
DTC (proposed)
tbd
macOS platforms with GNU gcc+gfortran 8.3.0 and mpich 3.3.1 MPI library
DTC (proposed)
tbd


Tier-3 platforms
Linux platforms with other combinations and/or other versions of the Intel or GNU compiler and MPI libraries than listed above; note: this urgency for providing a compiler template for these systems will depend on the portability scope of the UFS release
PGI compiler; note: even though a compiler template is provided, the code managers may decide to remove workarounds specifically for the PGI compiler from the codebase; in this case the code compiler may decide to provide notes (e.g. in the form of a README) on the modifications that were removed from the code
NAG compiler; note: there is currently no compiler template for this compiler
clang/flang compiler: currently an open source development, the flang compiler is designed as a Fortran front-end for the LLVM clang compiler and may provide an interesting alternative in the future if/once matured (see https://github.com/flang-compiler/flang/wiki/Roadmap for more information)
Status and long-term enhancement of portability
The different colors in the above tables/text denote the current and anticipated status for the UFS WeatherApp. Highlighted in green are systems that are currently tested as described in the table/text. Highlighted in yellow are systems/platforms that have to be tested as described prior to the UFS release (currently planned for December 2019). Blue colors denote systems/platforms to be supported as described in the long-term future.

Explain colors
State that we need additional resources to build more robust testing, centralized (in DTC?)

Deployment phases
Now
Later - Need Continuous Integration, run nightly, display results
