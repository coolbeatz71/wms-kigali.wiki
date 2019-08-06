### Versioning
The API url should include the version of the API such as for version 1, the url will be `/api/v1/resources`

### Request body
#### Success response
A success response should have the name of the resource in single and the body of the resouce
```
{
   "resourceName": Body of the resource
}
``` 
Example:
- Endpoint: `GET /api/v1/users/userId` (users is the resource that we are trying to access, but as we said in the response, we should use singular `user` instead of `users`)
- Expected response:
   ```
     {
       "user": {
          "id": uuid,
          "email": string,
          "firstName": string,
          "lastName": string
       }
     }
### Request Verbs

- GET for fetching data.
- POST for adding data.
- PUT for updating data 
- DELETE for deleting data.

### Searching, sorting, filtering and pagination
All of these actions are simply the query on one dataset. There will be no new set of APIs to handle these actions. We need to append the query params with the GET method API.
Let’s understand with few example how to implement these actions.

- *Sorting*: `GET /api/v1/articles?sort=category_asc` would sort articles by categories in ascending order.

- *Filtering*: `GET /api/v1/articles?category=it` would filter the articles list data that belong to its category.

- *Searching*: `GET /api/v1/articles?search=andela`

- *Pagination*: `GET /api/v1/articles?page=23` means get the list of articles on 2rd page.
