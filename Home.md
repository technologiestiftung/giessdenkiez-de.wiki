<img src="https://github.com/technologiestiftung/giessdenkiez-de/assets/52455010/578ade61-d653-4087-9a4c-8c366e5bbcc6.jpg" alt="Gieß den Kiez Wiki - logo" width="340"/>
<br><br/>

Welcome to Gieß den Kiez Wiki! This documentation should help you **set up your own Gieß den Kiez** and understand the different parts that compose it. The project is split into **four different repositories**, roughly organised in Backend, Frontend and Data Harvesters.

- [Frontend](https://github.com/technologiestiftung/giessdenkiez-de)
- [Backend / Database](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api)
- [DWD Harvester](https://github.com/technologiestiftung/giessdenkiez-de-dwd-harvester)
- [Pumpen Harvester](https://github.com/technologiestiftung/giessdenkiez-de-osm-pumpen-harvester)

We advise to read the READMEs of the above repositories in addition to this Wiki. To replicate the project on your own, we recommend you proceed in the following order:

### A. Set up Accounts

First and foremost, we encourage you to setup a **GitHub Account to fork all our repositories** and work on your own version of Gieß den Kiez. By doing so, you can pull the latest improvements from our upstream repository while we can keep the latest improvements from your side. Follow the spirit of the open source community and work open 👾

To make Gieß den Kiez work properly, you need to set up accounts at the following external providers:

1. [[Setup Mapbox|External Providers — Setup Mapbox]]
3. [[Setup Supabase|External Providers — Setup Supabase]]

**Since early summer 2023, we are not using any Auth0 and AWS services anymore. Instead, we migrated the trees data, the authentification and the user data to [Supabase](https://supabase.com/).**

### B. Set up the Backend

1. [[Configure Supabase|Backend-—-Configure-Supabase]]
3. [[Setup Your DWD Harvester|Backend — Setup Your DWD Harvester]]
4. [[Setup Your OSM Harvester|Backend — Setup Your OSM Harvester]]

### C. Setup the Frontend

1. [[Setup & Installation|Frontend — Installation and Setup]]
2. [[Configuration files|Frontend — Configuration files]]
3. [[Code Structure|Frontend — Code Structure]]
4. [[Working With Data|Frontend — Working With Data]]
5. [[How it works|Frontend — How it works]]
6. [[Testing & Code Quality|Frontend — Testing and Code Quality]]
7. [[Deploying on Vercel|Frontend — Deploying with Vercel]]

### Deprecated

Until early summer 2023, the project was using Auth0 and Terraform to setup the Backend using several AWS services. This was not proven to be developer friendly which is thy we migrated the while bacend to Supabase. However, the provide the following, deprecated wiki pages to understand the former setup and code.

❌ [[Set up Your Database|Backend — Setup Your Database]]

❌ [[Set up Your Database API|Backend — Setup Your Database API]]

❌ [[Set up Your User Management API|Backend — Setup Your User Management API]]

❌ [[Set up Your S3|Backend — Setup Your S3]]

In May 2024, we deprecated the use of the Vercel API and rely solely on the Supabase functionality. See the following deprecated wiki pages to understand the former setup and code.

❌ [[External‐Providers-‐-Setup‐Vercel]]

❌ [[Backend-‐-Deploy‐Your‐Vercel‐API]]