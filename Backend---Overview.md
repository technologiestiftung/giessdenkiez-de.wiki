# Giessdenkiez.de Backend


<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Giessdenkiez.de Backend](#giessdenkiezde-backend)
  - [General Overview](#general-overview)
  - [Prerequisites](#prerequisites)
  - [Getting Started](#getting-started)
    - [Setup your Database](#setup-your-database)
    - [Setup your Database API](#setup-your-database-api)
    - [Setup Your User Management API](#setup-your-user-management-api)
    - [Setup Your S3](#setup-your-s3)
    - [Setup Your OSM Pumps Harvester](#setup-your-osm-pumps-harvester)
    - [Setup Your DWD Harvester](#setup-your-dwd-harvester)

<!-- /code_chunk_output -->


## General Overview

The backend for the Giessdenkiez application consists of several services. At the heart of it we have an Application Programming Interface (API) written in Typescript running on a service called [vercel.com](https://vercel.com/) that handles the communication with the [Postgres](https://www.postgresql.org/) database where the tree data and the interaction of the users is stored. The database is currently located on [Amazon Web Services (AWS) Relational Database Service (RDS)](https://aws.amazon.com/rds/) but could also be running on bare metal on your server, or on other services like [Google Cloud SQL](https://cloud.google.com/sql), [Microsoft Azure](https://azure.microsoft.com/en-us/services/postgresql/), [render.com](https://render.com/docs/databases), [Supabase](https://supabase.io/database) or [Digitalocean](https://www.digitalocean.com/products/managed-databases/), just to name a few possibilities. 

Additionally we use [auth0.com](https://auth0.com/) to authenticate the users with the API. To give the users the possibility to delete their accounts we have a secondary API, also running on vercel.com, that handles the communication with the Auth0's management API.

To store some additional files (the geojson that has all the trees locations and the rain data for vector tile creation on [Mapbox](https://www.mapbox.com/https://www.mapbox.com/) our map provider) we use [AWS Simple Storage Service (S3)](https://aws.amazon.com/s3/) buckets.

Last we have a have two Python scripts (we call them harvesters) backed into [Docker](https://www.docker.com/) images. One that collects the information from [Open Street Maps (OSM)](https://www.openstreetmap.org/#map=6/51.330/10.453) about street pumps where people can get water. The other aggregates rainfall data from the [Deutsche Wetter Dienst (DWD)](https://www.dwd.de/DE/Home/home_node.html) in form of [Radolan radar data](https://www.dwd.de/DE/leistungen/radarklimatologie/radarklimatologie.html) and enriches the trees in our database with this information and also sends this via a S3 to Mapbox for the vector tiles. These are used in the mobile version of the application. These two scripts are run using [GitHub actions](https://github.com/features/actions) on an defined schedule.

Below you can find a list of all our public repositories that contain the source code.

* [AWS RDS Provisioning](https://github.com/technologiestiftung/giessdenkiez-de-aws-rds-terraform)
* [AWS S3 Provisioning](https://github.com/technologiestiftung/giessdenkiez-de-aws-s3-terraform)
* [Database API](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api)
* [User Management API](https://github.com/technologiestiftung/tsb-trees-api-user-management)
* [DWD Harvester](https://github.com/technologiestiftung/giessdenkiez-de-dwd-harvester)
* [OSM Harvester](https://github.com/technologiestiftung/giessdenkiez-de-osm-pumpen-harvester)

## Prerequisites

* [Node.js](https://nodejs.org/en/) (we recommend tools like [nvm](https://github.com/nvm-sh/nvm) or [asdf](https://asdf-vm.com/#/) to manage versions)
* [Git](https://git-scm.com/)
* [AWS CLI](https://aws.amazon.com/cli/)
* [asdf](https://asdf-vm.com/#/)
* [Terraform](https://www.terraform.io/)
* [Auth0.com](https://auth0.com/) Account
* [vercel.com](https://vercel.com/) Account
* [AWS](https://aws.amazon.com/) Account
* [GitHub](https://github.com) Account


## Getting Started


The instructions here are kept short. For some extended explanations see the README's from the referenced repositories.

### Setup your Database

```bash
git clone https://github.com/technologiestiftung/giessdenkiez-de-aws-rds-terraform.git gdk-rds
cd gdk-rds/terraform
mv terraform.tfvars.example terraform.tfvars
# fill in the blanks
asdf install
terraform init
terraform apply

```

* Make sure the Postgres extension [Postgis](https://postgis.net/) is installed. Use a tool like [pgadmin](https://www.pgadmin.org/), [postico](https://eggerapps.at/postico/), [TablePlus](https://www.tableplus.io/) or others to inspect your DB. Use the script [technologiestiftung/giessdenkiez-de-aws-rds-terraform/provisioning/enable-postgis-on-aws.sql](https://github.com/technologiestiftung/giessdenkiez-de-aws-rds-terraform/blob/88ecd6dd7e794d61068d2b30dcc2c015b75f6418/provisioning/enable-postgis-on-aws.sql) to do so.


* Clone the API repo and move into it

```bash
git clone https://github.com/technologiestiftung/giessdenkiez-de-postgres-api.git gdk-api
cd gdk-api
```

* Install all dependencies.

```bash
npm ci
```
* Add your database connection string your `.env` file in the root of the repository. **Hint!: Your connection string will be different**

```bash
echo DATABASE_URL="postgresql://[USER]:[PASSWORD]@[HOST]:[PORT]/[DATABASE]?schema=[SCHEMA]" >> .env
```

* Setup your tables using [Prisma](https://www.prisma.io/) and seed some data.

```bash
npx prisma db push --preview-feature --skip-generate
npx prisma db seed --preview-feature
```

If everything worked out you should now have the following table structure.

![RDD diagram of the database](assets/images/erd-trees-public.png)


### Setup your Database API

You can find more detailed explanations in the APIs repository.

* Login to your auth0.com account. The authorization of the API is based on [this tutorial](https://auth0.com/docs/quickstart/backend/nodejs). We are not using Express.js but the over all concept applies. The take away should be:
  * The credentials for your API (jwksuri, audience, issuer)
  * Tools for testing the API (obtaining a token). e.g.

```bash
curl --location --request POST 'https://YOUR_AUTH0_DOMAIN.eu.auth0.com/oauth/token' \
--header 'content-type: application/json' \
--data-raw '{
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "audience": "YOUR_AUDIENCE",
    "grant_type": "client_credentials"
}'
```


* Login to your vercel.com account

```bash
cd gdk-api
npm ci
# follow the instructions
npx vercel login
# deploy 
```

* Deploy once to setup the API (this will produce errors due to missing environment variables)

```bash
cd gdk-api
npx vercel
```

* Setup your variables

```bash
# the user for the postgres db
npx vercel env add user
# the database name
npx vercel env add database
# the database password
npx vercel env add password
# the host of the db, aws? render.com? localhost?
npx vercel env add host
# defaults to 5432
npx vercel env add port
# below are all taken from auth0.com
npx vercel env add jwksuri
npx vercel env add audience
npx vercel env add issuer
```

* Deploy again

```bash
npx vercel --prod
```

Your API should be up and running now. Test it by making a request to

```bash
curl --location --request GET 'https://YOUR-APIS-NAME.vercel.app//get?queryType=byage&start=1700&end=1799'
```

To test if your authentication works try to obtain a access token like mentioned above and then make a request to 

```bash
curl --location --request POST 'https://giessdenkiez-de-postgres-api.vercel.app//post' \
--header 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data-raw '{
    "queryType":"adopt",
    "tree_id":"REAL_TREE_ID_FROM_YOUR_DB",
    "uuid": "auth0|123"
}'
```

Hint!: Obtaining an access token for your API is only needed for development. The frontend application does not need to do this step. There we only pass the users token as Request Header `Authorization: Bearer YOUR_kUSERS_TOKEN` which can be retrieved for logged in users using the Auth0 Javascript SDK.



### Setup Your User Management API

The process to setup and deploy the user management API is nearly the same as for the database API with the difference that this API needs to be authorized to do requests against the "Auth0 Management API System API". Therefore we need to create an additional application within Auth0 which will be used as a kind of man in the middle to handle requests for the users.

See this beautiful diagram to understand the auth flow.


![Diagram showing the difference between the db api and the user management api](assets/images/auth-model.png)


The following environment variables are needed.

```bash
# The endpoint for the API to talk to auth0
AUTH0_MANAGEMENT_API_URL=https://YOUR_TENANT_NAME.eu.auth0.com/api/v2
# The endpoint where to get tokens for authentication
AUTH0_TOKEN_API_URL_MANAGEMENT_API=https://YOUR_TENANT_NAME.eu.auth0.com/oauth/token
# the identifier of the API within auth0.com
# This is the default system API
AUTH0_AUDIENCE_MANAGEMENT_API_AUDIENCE=https://YOUR_TENANT_NAME.eu.auth0.com/api/v2/

AUTH0_CLIENT_SECRET_MANAGEMENT_API=SOME_SECRET
AUTH0_CLIENT_ID_MANAGEMENT_API=SOME_CLIENT_ID
AUTH0_AUDIENCE_FRONTEND=YOUR_APIS_AUDIENCE_???_MYSTERIOUS
AUTH0_ISSUER=https://YOUR_TENANT_NAME.eu.auth0.com/

JWKS_URI=https://YOUR_TENANT_NAME.eu.auth0.com/.well-known/jwks.json
```

You can add them using the vercel CLI as described for the database API.


### Setup Your S3

### Setup Your OSM Pumps Harvester

### Setup Your DWD Harvester