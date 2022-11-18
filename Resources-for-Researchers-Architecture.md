# Overview

**Resources for Researchers** is an application to be embedded within Cancer.gov that allows researchers to search for various resources (datasets, lab tests, behavioral studies, etc) for use in their own research. While at this time there are only around 160 resources, which may grow, the feature will include a full-text search function which ultimately dictates some of our technology decisions.

# Assumptions

* The Application should not be tightly coupled to the Cancer.gov web site
  * This is a modern approach to web application development
  * This allows for reuse on other sites
  * As Cancer.gov will most likely be moving to a different delivery (CDE) technology next year some time, decoupling the application will almost entirely eliminate any rewrite efforts to integrate into the new platform
* Cloud technologies are not available to the organization yet, so this will be deployed on-premisis
  * Launching the platform on-premises will reduce the time to launch as well as security requirements.
* In the pilot phase there will be a small number of resources to be added each month. (1-2 per month)
  * During this phase the content will be managed by the OCPL team and not require a "friendly" user interface.
    * The OCPL team will be able to manage updates without needing a separate admin application

# Architecture

![image](https://user-images.githubusercontent.com/21063180/202806854-7da56396-6542-4845-bc9e-379594bb2de4.png)

## Components

 Componenent | Tech | Description
 --- | --- | ---
www | IIS / .NET 4.x | The main www.cancer.gov web site. This serves up the HTML, Javascript and Styling that make up the web site.
webapis | ?? | This is an API Gateway that sits in front of cancer.gov microservices. This allows us to transparently manage versioning and hosting of the services without requiring major changes to apps and configurations when those services change. This will most likely be an Apache web server working in reverse proxy mode. In the future it could be something like Amazon Web Service's API Gateway, which provides additional features such as API request limits, caching of requests, discovery of services and other things that a simple Apache proxy cannot support.
R4R App | Javascript / React | Self-Contained embeddable application that makes up the Resources for Researchers Application. This widget can be added anywhere within the www.cancer.gov site, or even on other web sites by including a Javascript file, stylesheet and a small block of HTML. The application runs within the visitors web browser and does not require any server side components. It retrieves the resources from the r4rapi microservice.
r4rapi | IIS / .NET Core 2.x | The resources for researchers micro-service that allows developers to build application that can find resources based on a number of different facets and/or full-text searching. They can also retrieve the full contents of a resource. This service is powered by Elasticsearch, which provides the searching functionality. The internal production URL will be https://r4rapi.
cancer.gov/v1, however, the public facing URL will be https://webapis.cancer.gov/r4r/v1.
r4r-content | Netlify CMS & Github | The content for the R4R api is created using Markdown with YAML front-matter. This is the same format used by many static site generators, Jekyll being the most popular. This allows us to combine the structured information needed for searching with the rich-text descriptive text of the content. Excel was considered at first, however it is too brittle for the structure of the content.<br><br>The content itself is stored in Github, which provides security, versioning and auditing support.<br><br>While editing the markup is easier than editing HTML, it still may pose a challenge to some members of our team. As such we will use Netlify CMS, which is a React-based Markdown editor, to edit the content. The tool runs within the user's browser and stores the resulting content in GitHub.<br><br>It should be noted that the Netlify CMS does require a small proxy service to broker Github authorization, so it is not 100%
browser based. The proxy uses Github OAuth capabilities to handle authorization without needing the users credentials - so all security aspects are handled by Github.
r4r-loader | Node JS | The loader is a small Javascript application that takes the data from Github, transforms it to match what the API needs, and stores it into Elasticsearch.
Search 1,2,3 | Elasticsearch | The Elasticsearch cluster that will store the R4R content for searching
