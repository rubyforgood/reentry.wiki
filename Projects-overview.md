## Projects Overview
Collecting health and human services data is time consuming and hard! 

Here 4 Reentry is developing data aggregation and distribution hub to help the existing network health and human services data aggregators better serve their users with a robust data collection and notification system. 

We have the advantage of using a fairy mature project in the Ohana API. It uses a data [specification](https://github.com/codeforamerica/ohana-api/wiki/Populating-the-Postgres-database-from-the-Human-Services-Data-Specification-%28HSDS%29-compliant-CSV-files). 

### Project Suggestions

**Stand up an Ohana API instance**

We are currently using the demo API from San Mateo. We can stand up an Ohana API instance, transform the [DOJ List](https://www.justice.gov/usao-md/page/file/941351/download) into HSDS compliant csv files and populate the database with that data. 

A ruby [gem](https://github.com/codeforamerica/ohanakapa-ruby) is available for consuming the ohana api.

**Create a better search service**
* Allows for user login
* Allows a user to input a website/url
* Crawl, scrape, parse, and store the inputted site text (maybe set an arbitrary depth)
* Tags relevant content (potentially based on [keywords](http://about.auntbertha.com/openeligibility))
* Has a search function that ranks the sites by relevance and presents them to the user in a list.

**Aggregation Service**
* Accesses two or more public data set (Like [this](https://data.baltimorecity.gov/Health/Homeless-Services/uukz-aw5g) and [DOJ List](https://www.justice.gov/usao-md/page/file/941351/download) )
* Programmatically consumes and transforms that data into HSDS format, then de-duplicates all of those separate entries. 
* Publishes the result of that process in an Ohana API service.