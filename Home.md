### Step 1
In powershell, after navigating to local repo directory
```powershell
docker build -f noble.Dockerfile -t wsl-whisper-step1 .
docker run --gpus all -t wsl-whisper-step1
```

### Step 2
In Docker Desktop, after clicking on wsl-whisper-step1 image and going to Exec tab
```bash
cd /rocker_scripts/
./install_whisper.sh
```

### Step 3
Stop wsl-whisper-step1 image and go back to powershell
```powershell
$containerId = docker ps -a --filter "ancestor=wsl-whisper-step1" --filter "status=exited" --format "{{.ID}}" | Select-Object -First 1
docker commit $containerId jmgirard/wsl-whisper
docker push jmgirard/wsl-whisper
```
