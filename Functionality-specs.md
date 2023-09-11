# Displaying Directus collection data as separate datasets/views in frontend #

## Overview ##
The application data is stored in a Directus database with a single collection called "People" that contains all information about people. In the frontend implemented with Next.js, this data needs to be displayed in multiple datasets based on person types, such as "Tallinn Traders" and "Members of Order".

## Requirements ##

- The "People" collection in Directus will contain all data about people, structured with appropriate fields to capture information like name, address, person type, etc.
- Presets will be created in Directus for each person type that needs to be displayed as a separate dataset in the frontend. These presets will define filters and displayed columns for each dataset.
- When displaying a dataset in the frontend, the appropriate Directus preset will be used to query only the relevant data from the "People" collection.
- The frontend data queries and display components will be implemented in Next.js and leverage the Directus SDK.
- Appropriate frontend navigation and filtering should be implemented for each dataset.
- Access controls and permissions configured in Directus should be respected in the frontend. **_It can be done only regarding presets. The  data itself is retrieved on client side and has to be public._**
- Presets will be created in Directus for each dataset displayed in the frontend. As an example:

**A preset called "list:traders" will be configured as follows:**

- Collection: People
- Scope: Role - Web App
- Layout: Table
- Name: list:traders
- Filter: person_type equals "trader"
- Displayed Columns: Configure needed columns in layout preview

Similar presets will be created for each frontend dataset, applying filters and column selection as needed.

**The following presets will be created for each dataset:**

1. list - Defines columns and filters for list view
2. grid - Defines columns and filters for grid view
3. detail - Defines columns for detail view

- Presets will follow a naming convention of `<type>:<collection>`
  For example:
  - list:traders
  - grid:traders
  - detail:traders
- The list and detail presets are required for each dataset
  - If *list* preset is missining, app will display *not found* page in production. In development message is displayed "Template for list view is missing"
  - If *detail* preset is missining, app will display *not found* page in production. In development message is displayed "Template for detail view is missing"
  - The *grid* preset is optional; if not defined, the grid view will not be available for that dataset in the frontend
- The frontend will utilize the presets to query and display the appropriate data for each view. For example:
  - The **list:traders** preset will be used for the Tallinn Traders list view
  - The **detail:traders** preset will be used for Tallinn Trader detail pages

 ## Frontend Implementation ##

The frontend configuration for each dataset displayed from Directus will include:

- Preset name - References the named preset in Directus e.g. "list:traders"
- Path - The frontend route that triggers the preset load e.g "/traders"
- When the configured path is opened by the user, the associated preset information will be retrieved, including:
  - Collection name
  - Filters
  - Displayed columns
  - Search parameters
- The Next.js implementation will use the Directus SDK to:
  - Query the collection using the preset configuration
  - Apply any additional frontend filters/searching
  - Map the API response data to the frontend components
- This will allow seamlessly loading and displaying the appropriate data on the frontend based on the preset configuration.
- The same process will occur for each configured dataset path, querying via its assigned preset.