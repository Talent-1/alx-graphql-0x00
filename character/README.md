# GraphQL Character Queries by ID

This task demonstrates how to query a specific character using GraphQL and an ID parameter.

## Objective
Fetch character details using the `character(id: ID!)` query.

## Fields Retrieved
- id
- name
- status
- species
- type
- gender

## Character IDs Used
- 1
- 2
- 3
- 4

Each `.graphql` file contains the query, and each corresponding `-output.json` file contains the expected response.
## Paginated Characters Query

This section demonstrates how to retrieve a paginated list of characters using the GraphQL `characters(page: Int)` query.

### Fields Retrieved
- id
- name
- status
- image

### Pages Queried
- Page 1
- Page 2
- Page 3
- Page 4
