# About UFS
This is the central repository for software that is part of the Unified Forecast System (UFS). UFS is a community-based, coupled, comprehensive Earth modeling system. The UFS numerical applications span local to global domains and predictive time scales from sub-hourly analyses to seasonal predictions. UFS is designed to support [the Weather Enterprise](https://www.weather.gov/about/weather-enterprise) and to be the source system for NOAA's operational numerical weather prediction applications. You can read more about the Unified Forecast System on the [UFS Portal](https://ufscommunity.org/).

# Applications and Components
UFS configurations that support particular forecast requirements are called **applications**. Each application usually combines a numerical model, data assimilation, post-processing, workflow, and other elements. Since these end-to-end applications must be structured in a very specific way for operational forecasts, it may be easier for others to use a simpler configuration - for example, without a full data assmilation system. Each distinct software element of an application is called a **component**.

# Umbrella Repositories
Each application can be thought of an umbrella that gathers under it all the components that it needs. The application repositories here are **umbrella repositories** that contains files with lists of links that point to the repositories of their constituent components. An umbrella repository can pull together all the software necessary to run an application although it doesn't contain much source code itself. 

# Status
The UFS project is in the process of moving as much UFS code as possible to github to support its co-development by a broad community of collaborators. The table below shows the applications that are included in UFS and the status of each.

| **Application**     |                    **Status (as of 9/16/2019)**                                         |
|---------------------|:---------------------------------------------------------------------------------------:|
| Medium-Range Weather (Weather) | Supported code release expected early 2020.                   |
| Subseasonal to Seasonal (S2S)  | Unsupported code release expected 2020.                       | 
| Hurricane                      | Unsupported code release expected 2020.                       |
| Short-Range Weather / Convection Allowing | Supported code release expected early 2020.        |
| Space Weather                  | No code release is currently scheduled.                       |
| Marine and Cryosphere          | No code release is currently scheduled.                       |
| Coastal                        | No code release is currently scheduled.                       |
| Air Quality                    | No code release is currently scheduled.                       |
 