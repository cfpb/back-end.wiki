| Product | Content pages  |  API's |  HTML5 API Clients ("Single page apps") |  Traditional Web Apps |
|---|---|---|---|---|
| What to build  | Wagtail page types and templates  |  Django app using Django REST Framework |  The API (if needed) and Wagtail page type and template to host the client |  A standard models / forms / views-based Django app. Often calling internal/external API’s |
| Where does the code live?  | cfgov-refresh  | cfgov-refresh (see exceptions)  |  cfgov-refresh |  cfgov-refresh (see exceptions)  |
| How to start  | Extend our existing library of page types and molecules  |  create a django app in the "api's" namespace  | Build the API first, then create a wagtail page to host the tool  |  Create a Django app at the top level of the repo. When feasible, consider providing Wagtail page-types instead of traditional views |
| How to ship  |  |   |   |   |
| How to change  |   |   |   |   |