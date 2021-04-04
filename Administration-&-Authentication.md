# Administration & Authentication

New user signup is permitted via a configuration parameter in the main application config, and is switched off by default. The desired use is to permit user signup only during initial release, to allow administration. It should then be deactivated to prevent unauthorized users from gaining admin access to the system.

Authenticated users should see options in the top nav header that are not visible to casual visitors, such as the Queries and Recipients pages.

Administrators have the ability to create or edit queries, though there are automated tasks to make it easy to generate sets of these, in order to avoid tedious data entry by hand. Once logged in, a user should see a 'Queries' navigation option, which will link to the queries listing page. From here, queries can be viewed, edited, created, or deleted.

Administrators also have access to the Recipients listing page, which displays all email addresses scraped from the SPARQL query response object returned by Wikidata. On this page you will also find the interface for initiating a batch job emailing these recipients with a reminder email.
