`PS C:\Users\...\Documentos\INGINF\S8\TFG> docker cp ./TFG_livelyAgeing/create_table.sql timescaledb:/tmp/create_table.sql `

Successfully copied 5.12kB to timescaledb:/tmp/create_table.sql


`PS C:\Users\1308l\OneDrive\Documentos\INGINF\S8\TFG> docker exec -it timescaledb bash`

postgres@5f6096fcc341:~$ psql -U postgres -d postgres -f /tmp/create_table.sql


Salir del cliente:
`\q`
