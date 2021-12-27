Samostatný HTTP server, jsou na něj cíleny požadavky klientů, které přeposílá příslušným serverům - jejich seznam udržuje pomocí HashMapy (klíčem je ID).

# API pro servery

## Přidání serveru

POST `/servers`

Vygeneruje unikátní ID, přidá server do seznamu serverů a pošle ID serveru.