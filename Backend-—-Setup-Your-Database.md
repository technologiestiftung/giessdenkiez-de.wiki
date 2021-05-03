# Setup your Database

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
