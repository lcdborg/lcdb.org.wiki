The relationship etreedb.org [db] has had with ibiblio is decades old.  db has prospered because of it and I'm very grateful for the consistent support ibiblio has given to the project.  I started writing a document for Mark and me for how to steer the future of db and I got stuck when I got to Google Cloud.  db has always been a non-entity so we cannot collect donations such as server resources.  Leaning on ibiblio for these resources is a privilege I am grateful for and won't take for granted.

db needs a rewrite.  The last major updates were done in 2011 and much of the code for the site still has roots in the original design from 1999.  Also, db does not have a brand.  The tainted name of `etree` continues to darken the doorstep of etreedb.org.  To solve these problems I propose a brand new website built on the backbone of the db database: The Live Concert Database (lcdb.org [lcdb]).  Building this new site will take time so db will continue to run and lcdb will be built on the same database so the sites will live in tandem.  Moving to lcdb will take years.

Over the years I have explored ways to rewrite db such as api.lcdb.org, api.etreedb.org, trove.lcdb.org, search.etreedb.org, and more.  I am confident my technical skills are now up to the task and the design I present below will carry lcdb far into the future.

The design of ibiblio's website support is insufficient for the lcdb project.  @cmpalmer of ibiblio has said Google Cloud is an option for a third party dev-ops platform that ibiblio can support and this proposal is for ibiblio to provide the billing account for the Google Cloud project `lcdb-org` owned by the lcdb.org organization and setup through the user admin@lcdb.org via https://admin.google.com

The `lcdb-org` project already exists on Google Cloud https://console.cloud.google.com/home/dashboard?organizationId=395873936451&project=lcdb-org and it is serving https://lcdb.org at this time.  I propose ibiblio resources be added to this existing project so they have administrative and billing access.  ibiblio can set up budgets within Google Cloud. 

As a full-time software engineer, I recommend Google Cloud to all my customers.  I set up and manage their projects as part of my work and I'm very adept at Google Cloud.  I would not need ibiblio's help with configuring the project on `lcdb-org` but I'm very open to learning from and teaching ibiblio my methods of Google Cloud development.  

**Here is the cost estimate from Google Cloud:**
https://cloud.google.com/products/calculator/#id=14167a17-af08-48e7-8539-60b1987b7a6f

The following network diagram shows the relationships between services and sites.

![network diagram](https://user-images.githubusercontent.com/493920/209578549-045ce6f5-ab44-4b6c-88d5-b6b920a1c815.png)


The Live Concert Database project uses many websites and services to get the job done.  These are the expected services and how they are configured in Google Cloud.

* https://github.com/TomHAnderson/etreedb.org - The private git repository for https://etreedb.org

* MySQL server - A Standard machine type with 1 vCPU, 3.75 GB, the smallest available through Google Cloud, may be sufficient for the time being.  The server will be single zone without high availability.  It will only be accessible via a private network with no public IP address.

* https://etreedb.org - The legacy site will run on Google Cloud and share the database server with https://graphql.lcdb.org  It will be deployed on Cloud Run.

* https://github.com/lcdborg/lcdb.org - This is the publicly available git repository for https://lcdb.org

* https://lcdb.org - This site is a Next JS application that uses https://graphql.lcdb.org as a data source.  It will be served via Cloud Run and new builds are triggered when the tag `production` is assigned to a release on github.

* https://staging.lcdb.org - This is the development site for https://lcdb.org.  Commits to the main branch of the git repository will trigger a new build on Cloud Run.

* https://github.com/lcdborg/graphql.lcdb.org - This is the publicly available git repository for https://graphql.lcdb.org

* https://graphql.lcdb.org - This is the heart of lcdb.  This site will connect to the same database as https://etreedb.org and will be developed over time.  It will also connect to Meilisearch.  It will be served via Cloud Run and new builds are triggered when the tag `production` is assigned to a release on github.

* https://graphql.staging.lcdb.org - This is the development site for https://graphql.lcdb.org.  Commits to the main branch of the git repository will trigger a new build on Cloud Run.  The production database will be used for staging databases too.

* worker-lcdb-org - A GCE instance that runs the same code base as https://graphql.lcdb.org and is used for a constantly running queue and maintenance of the database and application.  This will be created via an Instance Template in Google Cloud.

* https://github.com/lcdborg/meilisearch - A small git project for a Docker image for meilisearch-lcdb-org.

* meilisearch-lcdb-org - A GCE instance that runs Meilisearch.  This will be used for a document database for searching lcdb data.  This will be created via an Instance Template in Google Cloud.


