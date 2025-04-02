### Step 1
In PowerShell, after navigating to the local repo directory with `cd`:
```powershell
docker build -f noble.Dockerfile -t step1 .
docker run --gpus all -t step1
```

### Step 2
In Docker Desktop, after clicking on the `step1` container and going to the Exec tab:
```bash
./rocker_scripts/install_whisper.sh
```

### Step 3
Stop the `step1` image and go back to PowerShell
```powershell
$containerId = docker ps -a --filter "ancestor=step1" --format "{{.ID}}" | Select-Object -First 1
docker commit $containerId jmgirard/wsl-whisper
docker push jmgirard/wsl-whisper
docker tag jmgirard/wsl-whisper ghcr.io/jmgirard/wsl-whisper
docker push ghcr.io/jmgirard/wsl-whisper
```
