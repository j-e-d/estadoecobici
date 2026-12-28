Guarda la información sobre el estado del servicio de EcoBici en la Ciudad Autónoma de Buenos Aires.

Fuente: https://baecobici.com.ar/

## Feed alternativo

El scraper usa `https://logos.tembici.com.br/ecobici-production/gbfs/station_status.json` (GBFS 2.2). Si deja de funcionar, hay otro feed público del mismo sistema (GBFS 3.0, sin clave):

https://buenosaires.publicbikesystem.net/customer/gbfs/v3.0/gbfs.json

- Agrega bicis por modelo (`FIT`, `ICONIC`) y anclajes deshabilitados. La capacidad de cada estación está en `station_information`.
- No separa las bicis deshabilitadas en mecánicas y eléctricas.
- No es un reemplazo directo: cambia `num_bikes_available` por `num_vehicles_available`, los IDs (`station-2` pasa a ser `2`) y las fechas (texto ISO en lugar de segundos Unix). El nombre y la ubicación de las estaciones también están en `station_information`.
