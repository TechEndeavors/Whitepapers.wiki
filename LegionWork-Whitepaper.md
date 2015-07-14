#LegionWork Whitepaper
v0.1 - July 14th 2015

### Table of Contents

* [LegionWork Overview](#legionwork-overview)
* [Market Need](#market-need)
* [Competition](#competition)
* [Businesses](#businesses)
* [Workers](#workers)
* [Worker suitability](#worker-suitability)
* [Employers](#employers)
* [Charities](#charities)
* [Seeding the service](#seeding-the-service)
* [Anticipated Difficulties](#anticipated-difficulties)
* [Payment channels](#payment-channels)
* [Internal currency](#internal-currency)
* [Purchasing Time](#purchasing-time)
* [Selling Time](#selling-time)
* [Job Validation](#job-validation)
* [Paying Invoices](#paying-invoices)
* [Development Schedule](#development-schedule)
* [Infrastructure](#infrastructure)
* [Financial projections](#financial-projections)

---

## LegionWork Overview
LegionWork is a platform that allows individuals to donate time to charitable causes or to work directly in exchange for goods and services from participating merchants. 

## Market Need

## Competition

## Businesses

## Workers

## Worker Suitability

## Employers

## Charities

## Seeding the Service

## Anticipated Difficulties

## Payment Channels

## Internal Currency

## Purchasing Time

## Selling Time

## Job Validation

## Paying Invoices

## Development Schedule

## Infrastructure
LegionWork is being built API-first. The API is powered by the Lumen framework processed by HHVM, backed by a cluster of RethinkDB servers. There are two clusters of API servers. The first cluster is an publicly accessible API behind a HAProxy server hosted at AWS. The second API cluster is a private internally accessible API behind an internal HAProxy server, behind a firewall, hosted at another provider such as Rackspace.

The primary website will be static files that load the public API on AWS through Vue.js. There will be a secondary site hosted on web servers at another provider that consumes the private API through a wrapper and generates pages on demand. This site will be the failover site if the public API is ever down. Users without Javascript enabled will also be redirected to this failover site. 

There will be multiple sharded RethinkDB servers at each provider for load balancing, and those servers will be replicated to the secondary location. 

All publicly accessible sites and API's will be behind Cloudflare for varying levels of protection, obscurity,  and caching. All connections with Cloudflare will use IP6 connections only when possible, strict SSL configurations, HTTP Strict Transport Security, Authenticated Origin Pulls, and TLS 1.2 Only.

The public API security level will routinely be set to "Essentially Off". The dynamic site will routinely be set to "Medium" and the static site will be set to "Essentially Off"

In the database, all data will be encrypted with bcrypt using keys stored in environmental variables on the API servers. The key used to encrypt each piece of data will be identified with a unique identifier allowing for regular and automated key rotation. 

The infrastructure will be routinely monitored and will add additional RethinkDB or API or Web servers as necessary to deal with load requirements. 

## Financial Projections