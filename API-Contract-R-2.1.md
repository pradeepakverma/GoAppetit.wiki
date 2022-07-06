**GET /printers**
----
  Returns all printers in the system.
* **URL Params**  
  None
* **Data Params**  
  rest_id:102
* **Headers**  
  Content-Type: application/json  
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
