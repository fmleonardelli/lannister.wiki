## Consulta de cargos notificados ##
Este feature brinda la posibilidad a un cliente consultar los distintos cargos notificados a Lannister. El servicio cuenta con paginado el cual puede ser manipulado por el consumidor para tratar con una margen de datos acotado. Este páginado está administrado por dos variables:
* limit: cantidad de resultados a visuaizar. Si al request no se pasa un parámetro, este tomará por default el valor máximo de 100.
* offset: si al request no se le pasa este parámetro, este tomará por default el valor 0.
* total (informativo): muestra el total de "paginas" tomando como size de página el valor configurado en el limit.

### Detalle del servicio
URL:

                                                      localhost:8080/charges

Tipo de request

                                                               GET

Filtros(Query Params): 

                                                      
                                                      event_type: Option[String]
                                                      event_id: Option[String]
                                                      user_id: Option[String]
                                                      date_from: Option[String] -> "yyyy-MM-dd"
                                                      date_to: Option[String]   -> "yyyy-MM-dd"
                                                      limit: Option[Int]
                                                      offset_ Option[Int]

Output:

                             {
                              "items": [
                                         {
                                          "event_id": String,
                                          "amount": Double,
                                          "currency": String,
                                          "user_id": String,
                                          "event_type": String,
                                          "date": Instant
                                         }
                                       ],
                               "offset": Int,
                               "limit": Int,
                               "total": Int
                              }