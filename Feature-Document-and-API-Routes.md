Feature document outlining 2 MVP features.

## Feature 1: Groups

1. Create:
* POST: Create a Group
* Route: /api/groups

2. Read: 
* GET: Get All Groups
* Route: /api/groups

3. Update:
* PUT: Edit a Group
* Route: /api/groups/:groupId

4. Delete:
* DELETE: Delete a Group
* Route: /api/groups/:groupId


## Feature 2: Joining Groups

1. Create:
* POST: Request Membership to a Group
* Route: /api/groups/:groupId/membership

2. Read: 
* GET: Get All Members by Group
* Route: /api/groups/:groupId/members

3. Update:
* PUT: Edit a Group Membership
* Route: /api/groups/:groupId/membership

4. Delete:
* DELETE: Delete a Group Membership
* Route: /api/groups/:groupId/membership
