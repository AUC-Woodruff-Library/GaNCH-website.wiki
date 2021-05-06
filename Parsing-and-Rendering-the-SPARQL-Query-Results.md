### Parsing Sparql query results

The response is broken into two main parts, the head, containing the names of the data attributes returned, and the results themselves, returned in any object named ‘bindings.’ The head is an array, and the bindings an object. A typical response would look like this:

`response.head.vars`
`(8) ["organization", "organizationLabel", "street_address", "coordinate_location", "phone_number", "website", "county", "e_mail_address"]`

`response.results.bindings[2] // e.g. 3rd result returned in the response`
`{organization: {…}, organizationLabel: {…}, street_address: {…}, coordinate_location: {…}, phone_number: {…}, …}`

The response results separate data that, in practice, will be grouped together. Most notably, the organization and organizationLabel belong together to make hyperlinks:

`response.results.bindings[2].organization`
`{type: "uri", value: "http://www.wikidata.org/entity/Q69765238"}`
`response.results.bindings[2].organizationLabel`
`{type: "literal", xml:lang: "en", value: "New Georgia Public Library"}`

### Rendering

Because of this, the **query_helper** module includes a number of functions to parse these objects and rearrange them in a manner suitable for us in the Bootstrap table and the OpenStreetMap/Leaflet map.  Methods like **get_marker_pin_label** and **render_pin** exist to bridge this gap. Regarding the table, there was a need to consolidate the URI and human-readable name of each organization, to render the pair of data as a single column, rather than have separate columns taking up valuable space to show the name and the web address separately. Hence **merge_first_and_last_label** exists as a method to reduce these down to a single column. It trims both the head and the result bindings to merge these fields and allow a simpler table to be rendered. To allow the Bootstrap Table library to sort and search these fields, this method also decorates the response rows, adding keys like ‘as_link’ to allow table cells to be formatted appropriately when specific data is present. 

Most of the parsing of the Sparql query results is aimed at this reconciliation between the incoming data format and the desired UI and the chosen toolsets to implement that UI. The fact that users can structure their own queries and change the field names returned, as well as their order, necessitated keeping this very basic, and aimed at established practices within the user team. That is why, e.g., there are a few other utility functions like **swap_two_fields** here, as there was a need to rearrange the table presentation after the queries had been written and saved.

The primary intention behind these helper methods is to keep the page templates as simple and clear as possible. This section of **show.html.erb** generates a new pair of parsed header and body objects from the given query, passing along those variables to the table template for rendering:

  `<%-# render tables for desktop & mobile -%>`
  `<% headers, body = merge_first_and_label(@query.headers, @query.body) %>`

Further reading: [https://www.rubyguides.com/2020/01/rails-helpers/](https://www.rubyguides.com/2020/01/rails-helpers/)