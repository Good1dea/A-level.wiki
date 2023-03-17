# Endpoints
1. [Create a car](#Create a car)
2. [Get information about a car](#Get information about a car)
3. [Update user account](#Update user account)
4. [Delete a car from an order](#Delete a car from an order)
***
## Create a car
Type request: POST
URL: /cars
Parameters: none
Body request (JSON): 
{
  "manufacturer": "BMW",
  "color": "red",
  "price": 33333
}
Body response (JSON):
{
  "id": 1,
  "manufacturer": "BMW",
  "color": "red",
  "price": 33333
}
Response code: 201 CREATED

***
## Get information about a car
Type request: GET
URL: /stores/{store_id}/cars/{car_id}
Parameters: store_id, car_id
Body request (JSON): none
Body response (JSON):
{
  "id": 1,
  "manufacturer": "BMW",
  "color": "red",
  "price": 33333,
  "store_id": 1
}
Response code: 200 OK

***
## Update user account
Type request: PUT
URL: /users/{user_id}
Parameters: user_id
Body request (JSON): 
{
  "name": "Melkor",
  "email": "silmarils@arda.com",
  "password": "manweisaloser"
}
Body response (JSON):
{
  "id": 1,
  "name": "Melkor",
  "email": "silmarils@arda.com"
}
Response code: 200 OK

***
## Delete a car from an order
Type request: DELETE
URL: /orders/{order_id}/cars/{car_id}
Parameters: order_id, car_id
Body request (JSON):none
Body response (JSON): none
Response code: 204 NO CONTENT

