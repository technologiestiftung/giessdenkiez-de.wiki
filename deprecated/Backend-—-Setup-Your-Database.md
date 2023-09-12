
In this section you will find information on where you could host your database, how to get your schema up and running and how to seed some data into your database, so you can start developing and testing your API.

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Creating the Database](#creating-the-database)
  - [Why not AWS RDS?](#why-not-aws-rds)
- [Create Your Schema](#create-your-schema)
- [Seed Some Data](#seed-some-data)

<!-- /code_chunk_output -->



## Creating the Database

### Why not AWS RDS?

We used to maintain our database on AWS using Terraform. This has not proven to be developer friendly. Therefore we suggest to use other  providers like [render.com](https://render.com/), [supabase.io](https://supabase.io) or [digitalocean.com](https://digitalocean.com) to create a database.

---

If you still want to use AWS you can try our terraform setup. **Warning! here might be dragons!**

```bash
# Clone the repo
git clone https://github.com/technologiestiftung/giessdenkiez-de-aws-rds-terraform.git gdk-rds
# Move into the folder
cd gdk-rds/terraform
# Create your terraform secrets file, 
mv terraform.tfvars.example terraform.tfvars
# fill in the blanks in the file

# Install the used terraform version
asdf install
# Initialize your terraform environment
terraform init
# See if it works
terraform plan
# Apply the setup
terraform apply

```

* Make sure the Postgres extension [Postgis](https://postgis.net/) is installed. Use a tool like [pgadmin](https://www.pgadmin.org/), [postico](https://eggerapps.at/postico/), [TablePlus](https://www.tableplus.io/) or others to inspect your DB. Use the script [technologiestiftung/giessdenkiez-de-aws-rds-terraform/provisioning/enable-postgis-on-aws.sql](https://github.com/technologiestiftung/giessdenkiez-de-aws-rds-terraform/blob/88ecd6dd7e794d61068d2b30dcc2c015b75f6418/provisioning/enable-postgis-on-aws.sql) to do so.

---

Once your database is up and running and the Postgis extension is working. On render.com it is enabled by default, on supabase.io you need to flick a switch for that. [On digitalocean.com you need to connect to the DB](https://docs.digitalocean.com/products/databases/postgresql/resources/supported-extensions/) and use the `CREATE EXTNSION postgis` command.

 Make sure to get the following variables to setup your schema and seed some data.

* User (the username for the DB often this is just `postgres`)
* Host (where your DB is running. On render this is for example `frankfurt-postgres.render.com`)
* Port (by default this is `5432`)
* Passsword (**not** `123Password`)
* Database name (the name you gave your DB)
* Schema name (the schema where your data lives. By default this is `public`)

These will be needed when you run the API. You can also bring them all together to have `postgresql://` connection string. The format is:

```plain
postgresql://[USER]:[PASSWORD]@[HOST]:[PORT]/[DATABASE]?schema=[SCHEMA]
```
Some providers, like render.com, already provide you this string in their backend.

## Create Your Schema

* Clone the API repo and move into it.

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

* Setup your tables using [Prisma](https://www.prisma.io/).

```bash
npx prisma db push --preview-feature --skip-generate
```
If everything worked out you should now have the following table structure.

![RDD diagram of the database](assets/images/erd-trees-public.png)


## Seed Some Data

We already prepared some data so you can start playing with your database right away. You can find a [set of SQL scripts](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api/tree/master/prisma/seeds) in the APIs repo 
under `prisma/seeds`. All scripts in this folder will be executed by the `prisma db seed` command.

```bash
cd gdk-api
npx prisma db seed --preview-feature
```

If everything worked out you should have over 600k trees, some dummy watering and tree adoption and the basic geometries for the DWD harvester.  