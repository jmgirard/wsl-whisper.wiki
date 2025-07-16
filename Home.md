```
docker build --no-cache -f noble.Dockerfile -t jmgirard/wsl-whisper .
docker push jmgirard/wsl-whisper
docker tag jmgirard/wsl-whisper ghcr.io/jmgirard/wsl-whisper
docker push ghcr.io/jmgirard/wsl-whisper
```
