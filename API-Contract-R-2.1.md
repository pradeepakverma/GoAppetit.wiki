# POS APIs

**GET /printers**
----
  Returns all printers in the restaurant.
* **URL Params**  
  None
* **Data Params**  
  rest_id:102
* **Headers**  
  Content-Type: application/json
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW  
* **Success Response:**  
  status_code:**200**  
  **Content:**  
```
{
  printers: [
           {"name":"epson2","ip_address":10.150.4.90},
           {"name":"epson2","ip_address":10.150.4.91},
         ]
}
```

**POST /printer_pairing**
----
  Adds a new printer pairing and returns the new object.
* **URL Params**  
  none
* **Headers**  
  Content-Type: application/json
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW   
* **Data Params**  
```
  {
    rest_id:102
    device_id:2032
    printer_id: 3022
  }
```
* **Success Response:**  
* **status_code:** 200  
  **Content:**  
```
{
  id: 20134
  device_id:2032
  printer_id: 3022
}
```

# Portal APIs
**POST /printers**
----
  Adds a new printer and returns the new object.
* **URL Params**  
  None
* **Data Params**  
```
  {
    rest_id: 102
    name: xerox_1017
    ip_address: 10.1.150.93
  }
```
* **Headers**  
  Content-Type: application/json
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW   
* **Success Response:**  
* **status_code:** 200  
  **Content:**  
```
{ 
  printer_id:7045 
}
``` 

**PATCH /printers/:id**
----
  Updates fields on the specified printer and returns the updated object.
* **URL Params**  
  *Required:* `id=[7045]`
* **Data Params**  
```
  {
    rest_id: 102
    name: xerox_1017
    ip_address: 10.1.150.94
  }
```
* **Headers**  
  Content-Type: application/json  
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW
* **Success Response:** 
* **status_code:** 200  
  **Content:**  `{ printer_id=7045}`  
* **Error Response:**  
  * **status_code:** 404  
  **Content:** `{ error : "Printer doesn't exist" }`  
  OR  
  * **status_code:** 401  
  **Content:** `{ error : "You are unauthorized to make this request." }`

**DELETE /printers/:id**
----
  Deletes the specified product.
* **URL Params**  
  *Required:* `id=[7045]`
* **Data Params**  
  None
* **Headers**  
  Content-Type: application/json  
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW
* **Success Response:**  
  * **status_code:** 204
* **Error Response:**  
  * **status_code:** 404  
  **Content:** `{ error : "Printer doesn't exist" }`  
  OR  
  * **status_code:** 401  
  **Content:** `{error : "You are unauthorized to make this request." }`

**POST /terminals**
----
  Adds a new terminal and returns the new object.
* **URL Params**  
  None
* **Data Params**  
```
  {
    rest_id: 102
    device_name: pax_terminal_1017
    device_seq_no: 2102121
    device_type_id:4
    monoris_terminal_id:159
  }
```
* **Headers**  
  Content-Type: application/json
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW   
* **Success Response:**  
* **status_code:** 200  
  **Content:**  
```
{ 
  device_id: 1074
}
``` 

**PATCH /terminals/:id**
----
  Updates fields on the specified terminal and returns the updated object.
* **URL Params**  
  *Required:* `id=[1074]`
* **Data Params**  
```
  {
    rest_id: 102
    device_name: pax_terminal_1018
    device_seq_no: 2102121
    device_type_id:4
    monoris_terminal_id:161
  }
```
* **Headers**  
  Content-Type: application/json  
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW
* **Success Response:** 
* **status_code:** 200  
  **Content:**  `{ device_id=1074}`  
* **Error Response:**  
  * **status_code:** 404  
  **Content:** `{ error : "Terminal doesn't exist" }`  
  OR  
  * **status_code:** 401  
  **Content:** `{ error : "You are unauthorized to make this request." }`

**DELETE /printers/:id**
----
  Deletes the specified product.
* **URL Params**  
  *Required:* `id=[1074]`
* **Data Params**  
  None
* **Headers**  
  Content-Type: application/json  
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW
* **Success Response:**  
  * **status_code:** 204
* **Error Response:**  
  * **status_code:** 404  
  **Content:** `{ error : "Terminal doesn't exist" }`  
  OR  
  * **status_code:** 401  
  **Content:** `{error : "You are unauthorized to make this request." }`

**GET /terminals**
----
  Returns all terminals in the system for a restaurant.
* **URL Params**  
  None
* **Data Params**  
  rest_id:102
* **Headers**  
  Content-Type: application/json
  
  auth_token: czZCaGRSa3F0MzpnWDFmQmF0M2JW  
* **Success Response:**  
  status_code:**200**  
  **Content:**  
```
{
  terminals: [
              {
                device_name: pax_terminal_1017
                device_seq_no: 2102121
                monoris_terminal_id:161'
              },
              {
                device_name: pax_terminal_1018
                device_seq_no: 2102122
                monoris_terminal_id:162'
              }
         ]
}
```
