    FROM mongo:7.0
    RUN mkdir -p /data/db
    EXPOSE 27017
    VOLUME ["/data/db"]
    CMD ["mongod", "--bind_ip_all"]
