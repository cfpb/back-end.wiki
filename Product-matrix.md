| Product | Content pages  |  API's |  HTML5 API Clients ("Single page apps") |  Traditional Web Apps |
|---|---|---|---|---|
| What to build  | Wagtail page types and templates  |  Django app using Django REST Framework |  The API (if needed) and Wagtail page type and template to host the client |  A standard models / forms / views-based Django app. Often calling internal/external API’s |
| Where does the code live?  | cfgov-refresh  | cfgov-refresh (see exceptions)  |  cfgov-refresh |  cfgov-refresh (see exceptions)  |
| How to start  | Extend our existing library of page types and molecules  |  create a django app in the "api's" namespace  | Build the API first, then create a wagtail page to host the tool  |  Create a Django app at the top level of the repo. When feasible, consider providing Wagtail page-types instead of traditional views |
| How to ship  | With release cycle.  |  With release cycle. Consider getting API's deployed well in advance |  with release cycle |  with release cycle |
| How to change  | See below  | With the release cycle. Use [API versioning](http://www.django-rest-framework.org/api-guide/versioning/) to avoid breaking existing code  | See below  |  Generally with the release cycle. If using Wagtail, see guidelines below. If not, use feature flags to hide changes that must go live at a particular time/date. |

# How to handle Wagtail changes

## minor visual updates to a page:

make the changes as part of the release cadence

## extensive visual changes to a page:

- create a new template to reflect the new design
- edit the page type to allow for switching between old and new templates.
- on build and staging servers, feel free to switch back and forth between the designs

## visual and minor data model changes
- make the data model changes in such a way that doesn't break the current template
- follow the "extensive visual changes to a page" guidance above to make the visual changes

## Major data model changes
- create a new page type, and the corresponding template
- Editors can then replace the old page with the new one, at will
