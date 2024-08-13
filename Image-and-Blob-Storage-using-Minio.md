## Image and other Blob Storage for the application

When an application requires image and document storage, you shouldn't reach straight to the database. Files should be stored in a filesystem or fileshare. While your application can be configured to write files to a particular directory, it'll be of more benefit if file storage is managed by a service like Minio. This gives your files authentication, fine grained access control, change-notifications, etc. 

You can set up Minio to run directly on the hardware or in a container. The container approach is easier because you can easily pull, start, stop, and restart containers. To use the container approach, first define the `compose.yaml` file in a directory of your choice, e.g. ~/minio. Find below and example compose file:

```yaml
services:
  minio:
    image: minio/minio:latest
    container_name: minio
    restart: always
    environment:
      - MINIO_ROOT_USER=admin
      - MINIO_ROOT_PASSWORD=password
      # - MINIO_DOMAIN=minio.api.telex.im/minio
      # - MINIO_SERVER_URL=https://minio.api.telex.im/minio
      # - MINIO_BROWSER_REDIRECT_URL=https://minio.api.telex.im/minio-console
    ports:
      - "7100:9000" #  api port
      - "7200:9001" # console port
    volumes:
      - /data/minio:/data
    command: server /data --console-address ":9001"
```

The compose file above defines 3 key areas for running Minio: The environment variables, the ports, and the volume.

**Two environment variables** are defined for now, the MINIO_ROOT_USER and the MINIO_ROOT_PASSWORD. These variables define the super admin that can  access all parts of Minio console and the API. You use these details to log into the console, create buckets, access tokens, users, and configure the minio setup. These credentials are easy to guess so ensure you change them before running the compose command. 

The second key part is the **port mapping**, that define the ports where the Minio API and console will be exposed at. Normally, the API is used by applications through a normal REST API or an SDK. The console on the other hand presents the admin dashboard. Ensure the ports you choose for this are available on your computer. Here, they are defined as 7100, and 7200 for API and Console respectively.

The third key part is the **volume for persistent storage**. Since Minio works with files, it's safe to keep all it's files in a predefined location that you control. The compose file above defines /data/minio on the host side mapped to /data on the container side. Since you're only concerned about the host side, you should go ahead to create the storage directory as root using the command below: 

```sh
mkdir -p /data/minio
```

With all that explained, you can go ahead to start the Minio Docker container using the command below:

```d
docker compose up -d
```

You should be able to access the Minio console on port 7200 and the server on port 7100. You should login to the console as root and then create your first bucket, then create an access key and restrict it's permission to the created bucket. 
