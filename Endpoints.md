# Endpoints

***
## 1. Create a car
+ ***Type request:*** POST
+ ***URL:*** /cars
+ ***Parameters:*** none
+ ***Body request (JSON):*** 
{
  "manufacturer": "BMW",
  "color": "red",
  "price": 33333
}
+ ***Body response (JSON):***
{
  "id": 1,
  "manufacturer": "BMW",
  "color": "red",
  "price": 33333
}
+ ***Response code:*** 201 CREATED

***
## 2. Get information about a car
+ ***Type request:*** GET
+ ***URL:*** /stores/{store_id}/cars/{car_id}
+ ***Parameters:*** store_id, car_id
+ ***Body request (JSON):*** none
+ ***Body response (JSON):***
{
  "id": 1,
  "manufacturer": "BMW",
  "color": "red",
  "price": 33333,
  "store_id": 1
}
+ ***Response code:*** 200 OK

***
## 3. Update user account
+ ***Type request:*** PUT
+ ***URL:*** /users/{user_id}
+ ***Parameters:*** user_id
+ ***Body request (JSON):*** 
{
  "name": "Melkor",
  "email": "silmarils@arda.com",
  "password": "manweisaloser"
}
+ ***Body response (JSON):***
{
  "id": 1,
  "name": "Melkor",
  "email": "silmarils@arda.com"
}
+ ***Response code:*** 200 OK

***
## 4. Delete a car from an order
+ ***Type request:*** DELETE
+ ***URL:*** /orders/{order_id}/cars/{car_id}
+ ***Parameters:*** order_id, car_id
+ ***Body request (JSON):*** none
+ ***Body response (JSON):*** none
+ ***Response code:*** 204 NO CONTENT

***
## 5. Get all cars (server error) 
+ ***Type request:*** GET
+ ***URL:*** /cars
+ ***Parameters:*** none
+ ***Body request (JSON):*** none
+ ***Body response (JSON):*** none
+ ***Response code:*** 500 INTERNAL SERVER ERROR

***
## 6. Update user account (no rights error)
+ ***Type request:*** PUT
+ ***URL:*** /users/{user_id}
+ ***Parameters:*** user_id
+ ***Body request (JSON):*** {
  "name": "Melkor",
  "email": "silmarils@arda.com",
  "password": "manweisaloser"
}
+ ***Body response (JSON):*** none
+ ***Response code:*** 403 FORBIDDEN


