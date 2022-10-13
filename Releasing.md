## Releasing

```sh
# Create a builder for the Docker images
docker buildx create --name mybuilder --use --bootstrap

# Create the tag
git tag -a v0.7.4 -m "v0.7.4"

# Use the dockerx task for each one of the containers
make jetstream-controller-dockerx ver=0.7.4
make nats-server-config-reloader-dockerx ver=0.7.4
make nats-boot-config-dockerx ver=0.7.4

# Push the tag
git push origin main v0.7.4
```
