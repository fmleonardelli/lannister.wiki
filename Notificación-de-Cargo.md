## Notificación de cargo ##
Este feature brinda la posibilidad a un cliente notificar un nuevo cargo relacionado a un servicio brindado por mercado libre.

### Detalle del servicio 
URL: 
                                                                                  
                                                       http://localhost:8080/charges


Request type:                                                                     
                                                               
                                                                   POST

Body:
 
                                             "event_id": String                -> Ej: "123456478"
	                                         "event_type": String              -> Ej: "CLASIFICADO"
 	                                         "amount": Double                  -> Ej: 12.5
	                                         "currency": String                -> Ej: "ARS"
	                                         "user_id": String                 -> Ej: "name.lastname"
	                                         "date": Instant                   -> Ej: "2019-11-10T23:23:00.000Z"

### Consideraciones
* Los event_type soportados son: CLASIFICADO, VENTA, ENVIO, FIDELIDAD, PUBLICIDAD, MERCADOPAGO, MERCADOSHOP
* Currency: ARS, USD
