It is possible to deploy the Poster Picker with Docker. The easiest way to do this is with a `docker-compose.yml` file.
Below is an example of a `docker-compose.yml` file:

```yml
services:
  main:
    container_name: main
    hostname: main
    build: .
    ports:
      - "3000:3000"
    environment:
      - POCKETBASE_URL=http://pocketbase:5000
      - ORIGIN={URL where site is hosted}

  pocketbase:
    container_name: pocketbase
    hostname: pocketbase
    build: ./pocketbase
    ports:
      - "5000:5000"
    volumes:
      - {/path/to/database}:/pb/pb_data
```