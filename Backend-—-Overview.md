<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [WIP API Migration](#wip-api-migration)
	- [General Overview](#general-overview)
	- [Prerequisites](#prerequisites)
	- [Birds Eye View (Stack)](#birds-eye-view-stack)

<!-- /code_chunk_output -->

# WIP API Migration

We are in the process of moving the API and database to Supabase. This wiki is currently outdated. Please refer to the [backend repo](https://github.com/technologiestiftung/giessdenkiez-de-supabase/) for up to date infos on how to provision and deploy the database.

![](./assets/images/wip.png)

## General Overview

The backend for the Giessdenkiez application consists of several services. At the heart of it we have an Application Programming Interface (API) written in Typescript running on a service called [vercel.com](https://vercel.com/) that handles the communication with the [Postgres](https://www.postgresql.org/) database where the tree data and the interaction of the users is stored. The database is currently located on [Amazon Web Services (AWS) Relational Database Service (RDS)](https://aws.amazon.com/rds/) but could also be running on bare metal on your server, or on other services like [Google Cloud SQL](https://cloud.google.com/sql), [Microsoft Azure](https://azure.microsoft.com/en-us/services/postgresql/), [render.com](https://render.com/docs/databases), [Supabase](https://supabase.io/database) or [Digitalocean](https://www.digitalocean.com/products/managed-databases/), just to name a few possibilities.

Additionally we use [auth0.com](https://auth0.com/) to authenticate the users with the API. To give the users the possibility to delete their accounts we have a secondary API, also running on vercel.com, that handles the communication with the Auth0's management API.

To store some additional files (the geojson that has all the trees locations and the rain data for vector tile creation on [Mapbox](https://www.mapbox.com/https://www.mapbox.com/) our map provider) we use [AWS Simple Storage Service (S3)](https://aws.amazon.com/s3/) buckets.

Last we have two Python scripts (we call them harvesters) backed into [Docker](https://www.docker.com/) images. One that collects the information from [Open Street Maps (OSM)](https://www.openstreetmap.org/#map=6/51.330/10.453) about street pumps where people can get water. The other aggregates rainfall data from the [Deutsche Wetter Dienst (DWD)](https://www.dwd.de/DE/Home/home_node.html) in form of [Radolan radar data](https://www.dwd.de/DE/leistungen/radarklimatologie/radarklimatologie.html) and enriches the trees in our database with this information and also sends this via a S3 to Mapbox for the vector tiles. These are used in the mobile version of the application. These two scripts are run using [GitHub actions](https://github.com/features/actions) on an defined schedule.

Below you can find a list of all our public repositories that contain the source code.

- [AWS RDS Provisioning](https://github.com/technologiestiftung/giessdenkiez-de-aws-rds-terraform)
- [AWS S3 Provisioning](https://github.com/technologiestiftung/giessdenkiez-de-aws-s3-terraform)
- [Database API](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api)
- [User Management API](https://github.com/technologiestiftung/tsb-trees-api-user-management)
- [DWD Harvester](https://github.com/technologiestiftung/giessdenkiez-de-dwd-harvester)
- [OSM Harvester](https://github.com/technologiestiftung/giessdenkiez-de-osm-pumpen-harvester)

## Prerequisites

- [Node.js](https://nodejs.org/en/) (we recommend tools like [nvm](https://github.com/nvm-sh/nvm) or [asdf](https://asdf-vm.com/#/) to manage versions)
- [Git](https://git-scm.com/)
- [AWS CLI](https://aws.amazon.com/cli/)
- [asdf](https://asdf-vm.com/#/)
- [Terraform](https://www.terraform.io/)
- [auth0.com](https://auth0.com/) Account
- [vercel.com](https://vercel.com/) Account
- [mapbox.com](https://mapbox.com/) Account
- [AWS](https://aws.amazon.com/) Account
- [GitHub](https://github.com) Account

The instructions here are kept short. For some extended explanations see the README's from the referenced repositories.

**Hint!:** We use Terraform to maintain or infrastructure. This is optional. You can set this all up in the AWS console. Having all infrastructure as code makes it easier de develop, maintain and also to tear it down. If you like to use terraform, make sure to follow the [AWS getting started guide](https://learn.hashicorp.com/collections/terraform/aws-get-started) to setup your credentials right and understand the underlying concept.

## Birds Eye View (Stack)

[![Birds eye view of the software stack plus dataflow and infrastructure](./assets/images/stack.png)](./assets/images/stack.png)
