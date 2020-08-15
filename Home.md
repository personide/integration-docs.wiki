
# Getting Started with Server-Rendered CMSes

### Editable Store ID field in CMS settings

This is used in building the `connect.personide.com/js/:id` script tag which is included on all public facing pages

### Use of Personide Connect PHP SDK

- Event object factory
- HTTP Wrapper around Personide Connect API product sync events

### JavaScript Injections

On public facing pages, a global array containing events that occurred since last page load

### HTML Injections

Connect JS Library is capable of implicitly picking some information from personide specific HTML Tags from the webpage 

- Cart data
- Logged-in User Data
- Page Type (required)


### [View Integration Guide](https://github.com/personide/integration-docs/wiki/Integration-Guide)