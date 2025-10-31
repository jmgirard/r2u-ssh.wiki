# Step 0: Setup

[Github > Settings > Developer Settings > Personal access tokens > Tokens (classic)](https://github.com/settings/tokens)

```powershell
echo <github-personal-access-token> | docker login ghcr.io -u <github-username> --password-stdin
```

# Step 1: Build on Mac (Apple Silicon) for linux/arm64

```bash
VER="noble"
docker buildx build --platform linux/arm64 --load --no-cache -f ${VER}.Dockerfile -t jmgirard/r2u-ssh:${VER}-arm64 .
docker push jmgirard/r2u-ssh:${VER}-arm64
docker tag jmgirard/r2u-ssh:${VER}-arm64 ghcr.io/jmgirard/r2u-ssh:${VER}-arm64
docker push ghcr.io/jmgirard/r2u-ssh:${VER}-arm64
```

# Step 2: Build on Windows for linux/amd64

```powershell
$VER = "noble"
docker build --no-cache -f "$VER.Dockerfile" -t "jmgirard/r2u-ssh:$VER-amd64" .
docker push "jmgirard/r2u-ssh:$VER-amd64"
docker tag "jmgirard/r2u-ssh:$VER-amd64" "ghcr.io/jmgirard/r2u-ssh:$VER-amd64"
docker push "ghcr.io/jmgirard/r2u-ssh:$VER-amd64"
docker manifest rm "jmgirard/r2u-ssh:$VER"
docker manifest create "jmgirard/r2u-ssh:$VER" `
    "jmgirard/r2u-ssh:$VER-amd64" `
    "jmgirard/r2u-ssh:$VER-arm64"
docker manifest annotate "jmgirard/r2u-ssh:$VER" "jmgirard/r2u-ssh:$VER-amd64" --arch amd64
docker manifest annotate "jmgirard/r2u-ssh:$VER" "jmgirard/r2u-ssh:$VER-arm64" --arch arm64
docker manifest push "jmgirard/r2u-ssh:$VER"
docker manifest rm "jmgirard/r2u-ssh:latest"
docker manifest create "jmgirard/r2u-ssh:latest" `
    "jmgirard/r2u-ssh:$VER-amd64" `
    "jmgirard/r2u-ssh:$VER-arm64"
docker manifest annotate "jmgirard/r2u-ssh:latest" "jmgirard/r2u-ssh:$VER-amd64" --arch amd64
docker manifest annotate "jmgirard/r2u-ssh:latest" "jmgirard/r2u-ssh:$VER-arm64" --arch arm64
docker manifest push "jmgirard/r2u-ssh:latest"
docker manifest rm "ghcr.io/jmgirard/r2u-ssh:$VER"
docker manifest create "ghcr.io/jmgirard/r2u-ssh:$VER" `
    "ghcr.io/jmgirard/r2u-ssh:$VER-amd64" `
    "ghcr.io/jmgirard/r2u-ssh:$VER-arm64"
docker manifest annotate "ghcr.io/jmgirard/r2u-ssh:$VER" "ghcr.io/jmgirard/r2u-ssh:$VER-amd64" --arch amd64
docker manifest annotate "ghcr.io/jmgirard/r2u-ssh:$VER" "ghcr.io/jmgirard/r2u-ssh:$VER-arm64" --arch arm64
docker manifest push "ghcr.io/jmgirard/r2u-ssh:$VER"
docker manifest rm "ghcr.io/jmgirard/r2u-ssh:latest"
docker manifest create "ghcr.io/jmgirard/r2u-ssh:latest" `
    "ghcr.io/jmgirard/r2u-ssh:$VER-amd64" `
    "ghcr.io/jmgirard/r2u-ssh:$VER-arm64"
docker manifest annotate "ghcr.io/jmgirard/r2u-ssh:latest" "ghcr.io/jmgirard/r2u-ssh:$VER-amd64" --arch amd64
docker manifest annotate "ghcr.io/jmgirard/r2u-ssh:latest" "ghcr.io/jmgirard/r2u-ssh:$VER-arm64" --arch arm64
docker manifest push "ghcr.io/jmgirard/r2u-ssh:latest"
```
