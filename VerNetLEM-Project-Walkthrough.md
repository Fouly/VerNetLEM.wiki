# Abstract

Due to the shift of power production from highly centralised power plants to decentralised power production with renewable energy, the role of local distribution networks has changed. Originally, these networks were designed to distribute electric power from a centralised source to consumers. However, nowadays, the increasing number of climate-dependent decentralised energy production systems connected to local distribution networks, such as photovoltaics, affect the network stability. Thus, network operators need decision support methodology in order to cope with the network uncertainty. As a central part of the decision support system, climate-dependent forecast for feed-in power is required with high spatial resolution.

# Introduction

In this contribution, a method for feed-in power prediction from photovoltaics, based on georeferenced power production and climate data is described. The method takes into account that photovoltaic power production is influenced by various parameters: 
1. geographical location on earth and orientation of the panels, 
2. time of the year (changing sun elevation over the year), 
3. time of the day (HOSTE ET AL. 2009) (changing sun position over each day), 
4. climate (e.g. weather, wind, cloud, atmospheric conditions, etc…), 
5. shadowing effects caused by local topography (SALVATORE & FRANCISCO 2015), and 
6. panel-specific parameters (e.g. efficiency of the solar panel, condition like dust, dirt or snow cover). 
Whereas, the aforementioned parameters (1-5) do play a pivotal role in the global horizontal irradiance (GHI), diffuse horizontal irradiance (DHI), and shortwave radiation received on the Earth surface, the panel-specific parameters are highly individual.
Within the course of this research, diverse meteorological aspects that play a role in the feed-in power have been investigated.

# Road map
![Overview of the proposed approach](https://user-images.githubusercontent.com/4009846/45151196-f0226c80-b1cd-11e8-88fe-815900f8f50a.png)

# Acquisition of power production data from photovoltaics stations

The first step in this research project was to obtain a reliable and continuous stream of photovoltaic power production data. Online services for providing crowd sourced photovoltaic power data, such as PVOutput were inspected and analysed. More than 50 photovoltaic stations in the area of Utrecht (Netherlands) were picked from PVOutput and selected for further investigation as shown in the figure below.
![PVOutput stations](https://user-images.githubusercontent.com/4009846/45159111-31bf1180-b1e6-11e8-9748-3b116529a844.png)

# Acquisition of power production data from photovoltaics stations - Implementation

In order to store the PVOutput production data, FME workbench has been created 

FME Workbench: PVOutput_Customise_ChartGenerator_Observations_Final_All_Stations.fmw
[PVOutput_Customise_ChartGenerator_Observations_Final_All_Stations.zip](https://github.com/RWTH-EBC/AixLib/files/2379313/PVOutput_Customise_ChartGenerator_Observations_Final_All_Stations.zip)

MySQL Table: `pvoutputdb`.`attenuation_smoothed`

The same workflow has been applied on the EnBW ODR and the PVOutput data and the readings have been geo-referenced and stored in a geo-database in order to allow for spatial analysis, such as spatial autocorrelation of the power production data, spatial interpolation, and spatial correlation with meteorological data (see 3.5).

In this section, we will explain in details the creation of the database schema for the feed-in power from photovoltaic power production data. They were then stored in the database named ‘PVOutput’ and ‘EnBW_ODR’ respectively. ‘Stations’ table was created as shown in tables 1 & 2.
The stations were then connected to the feed-in power production through the foreign key located at the observations table called ‘fk_station_id’ allowing it to have a one-to-many relationship, whereas one station can have many power production readings throughout the day / month / year. The ‘observation’ table is created as shown in table 3.

![](https://user-images.githubusercontent.com/4009846/45164895-dac03900-b1f3-11e8-8774-ba66bd76ece5.png)

Each station’s power reading has a date-time stamp, actual power that has been produced, maximum power that is could be produced at this point in time by this very station under clear-sky condition, normalised power. Other attributes that have been created are being used during the process of normalised power generation.