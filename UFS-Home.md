# About UFS
This is the central repository for software that is part of the Unified Forecast System (UFS). UFS is a community-based, coupled, comprehensive Earth modeling system. The UFS numerical applications span local to global domains and predictive time scales from sub-hourly analyses to seasonal predictions. UFS is designed to support [the Weather Enterprise](https://www.weather.gov/about/weather-enterprise) and to be the source system for NOAA's operational numerical weather prediction applications. You can read more about the Unified Forecast System on the [UFS Portal](https://ufscommunity.org/).

# Applications and Components
UFS **applications** are configurations that support particular forecast requirements. Each application usually combines a numerical model, data assimilation, post-processing, workflow, and other elements. Since these end-to-end applications must be structured in a very specific way for operational forecasts, it may be easier for others to use a simpler configuration - for example, one without a full data assmilation system. Each distinct software element of an application is called a **component**.

# Umbrella Repositories
Each application can be thought of an umbrella that gathers under it all the components that it needs. Application repositories are **umbrella repositories** that contains files with lists of links that point to the repositories of their constituent components. An umbrella repository can pull together all the software necessary to run an application although it doesn't contain much source code itself. 

# Status Dashboard
The UFS project is in the process of moving as much UFS code as possible to GitHub to support co-development by a broad community of collaborators. The table below shows the applications that are included in UFS and the status of each.

| **Application**                |  Status  | **GitHub Repository**       |      **Supported Release**             |
|--------------------------------|----------|-----------------------------|----------------------------------------|
| Medium-Range Weather (Weather) | In development | ufs-weather-app repository / wiki      | Expected early 2020.  |
| Subseasonal to Seasonal (S2S)  | In development | Not yet available.     | Expected during 2020.                 | 
| Hurricane                      | In development | Not yet available.     | Expected during 2020.                 |
| Short-Range Weather / Convection Allowing | In development | Not yet available. | Expected during 2020.          |
| Space Weather                  | In development | Not yet available.     | Expected durung 2020.                 |
| Marine and Cryosphere          | In development | Not yet available.     | Not currently scheduled.              |
| Coastal                        | In development | Not yet available.     | Not currently scheduled.              |                
| Air Quality                    | In development | Not yet available.     | Not currently scheduled.              |
 