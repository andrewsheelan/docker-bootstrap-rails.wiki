

### docker-compose.yml

```
  opensearch:
    image: opensearchproject/opensearch:latest
    environment:
      - plugins.security.disabled=true
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m" # minimum and maximum Java heap size, recommend setting both to 50% of system RAM
      - bootstrap.memory_lock=false
      - discovery.type=single-node
    mem_limit: 2g
    volumes:
      - opensearch:/usr/share/opensearch/data
    ports:
      - 9200:9200
      - 9600:9600 # required for Performance Analyzer
```

Add volume

```
volumes:
   ...
  opensearch:
```

Add environment
```
    environment:
      ...
      OPENSEARCH_URL: http://opensearch:9200
```