# Step 0: Enable Multi-arch Builder (once per machine)

```
docker buildx create --use
```

# Step 1: Build for amd64 and arm64 (once per version)

```
docker buildx build --platform linux/amd64,linux/arm64 -f noble.Dockerfile -t jmgirard/r2u-ssh:latest -t jmgirard/r2u-ssh:noble --push .
```