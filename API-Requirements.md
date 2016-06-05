## Represent budget structure using core Wordpress functionality

The "content object" is a budget line item -- a single row of the data table. In addition to standard minimal "post" functionality (title, content) most important descriptions exist as custom fields or taxonomies.

### Custom fields vs Taxonomies: when to use

**Custom fields** should be used for descriptions with arbitrary values (e.g., dollar amounts).

**Taxonomies** should be used for descriptions whose values need to be normalized to a limited set of expected values (e.g., status keywords, department names)

## Oakland Budget core taxonomies

**Fiscal Year**

- 2015-16
- 2016-17
- etc

**Adoption Status**

- proposed
- amendment
- adopted

**Account Type / Category** _[hierarchical]_

- account type
  - account category
- expense 
  - sworn salaries
  - city vehicle rentals
  - etc
- revenue
  - property tax
  - real estate transfer tax
  - etc

**Agency Structure** _[hierarchical]_

- Department
  - Division
    - Org

**Fund**

- General Fund
- Sewer Service Fund
- etc

## Mapping from tables to taxonomies: requirements

Resolve redundant names 
- automatically when possible, and manually via admin UI

Use unique IDs
- map identification codes in tables to canonical taxonomy items to reduce redundancy, avoid name collisions, and increase accuracy of year-over-year comparisons

Validation logic
- core taxonomies should enforce one-to-many relationships from budget item to description
- some descriptions are required (e.g., dollar amount, status)
