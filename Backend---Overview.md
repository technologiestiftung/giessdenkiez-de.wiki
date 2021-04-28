# Giessdenkiez.de Backend

## All The Components

The backend for the Giessdenkiez application consists of several services. At the heart of it we have an Application Programming Interface (API) written in Typescript running on a service called vercel.com that handles the communication with the Postgres database where the tree data and the interaction of the users is stored. The database is currently located on Amazon Web Services (AWS) but could also be running on bare metal on your server, or on other services like Google Cloud, Microsoft Azure, render.com, Supabase or Digitalocean. To name a few. 

Additionally we use auth0.com to authenticate the users with the API. To give the users the possibility to delete their accounts we have a secondary API, also running on vercel.com, that handles the communication with the Auth0's management API. To store some additional files (the geojson that has all the trees locations and the rain data for vector tile creation on Mapbox our map provider) we use AWS S3 buckets.

Last we have a have two Python scripts (we call them harvesters) backed into Docker images. One that collects the information from Open Street Maps (OSM) about street pumps where people can get water. The another aggregates rainfall data from the Deutsche Wetter Dienst (DWD) in form of Radolan Radar data and enriches the trees in our database with this information and also sends this via a S3 to Mapbox for the vector tiles. These are used in the mobile version of the application. These two scripts are run using GitHub actions on an defined schedule.

Below you can find a list of all our public repositories that contain these services.

* [Database API](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api)
* [User Managament API](https://github.com/technologiestiftung/tsb-trees-api-user-management)
* [DWD Harvester](https://github.com/technologiestiftung/giessdenkiez-de-dwd-harvester)
* [OSM Harvester](https://github.com/technologiestiftung/giessdenkiez-de-osm-pumpen-harvester)

