# Bash
### clipboard --> bash
```bash
tr -d '\r' < /dev/clipboard > setup.sh && bash setup.sh && rm setup.sh
```

### .tex&.docx --> .txt
```bash
python -c "
import os, zipfile, xml.etree.ElementTree as ET
with open('combined_output.txt', 'w', encoding='utf-8') as out:
    for root, _, files in os.walk('.'):
        for f in sorted(files):
            path = os.path.join(root, f)
            if f.endswith('.tex'):
                out.write(f'=== {path} ===\n')
                with open(path, encoding='utf-8', errors='replace') as tf:
                    out.write(tf.read() + '\n\n')
            elif f.endswith('.docx') and not f.startswith('~$'):
                out.write(f'=== {path} ===\n')
                try:
                    xml = zipfile.ZipFile(path).read('word/document.xml')
                    text = '\n'.join(''.join(p.itertext()) for p in ET.fromstring(xml).iter() if p.tag.endswith('}p'))
                    out.write(text + '\n\n')
                except Exception as e:
                    out.write(f'[Skipped: {e}]\n\n')
print('DONE!')
"
```

---

# LaTeX
```bash
sh /c/texlive/2026/texmf-dist/scripts/bibexport/bibexport.sh -o references.bib Manuscript.aux
```

---

# DOCKER
### DOCKER IMAGE
```bash
# Build Docker image with tag
docker build -t my-go-app .

# Run docker-compose
docker-compose up

# Run container from 'getting-started' image, map port 3000
docker run -dp 3000:3000 getting-started

# Run 'my-go-app' image, interactive mode, map port 8080:8081
docker run -it -p 8080:8081 my-go-app

# Run 'my-go-app' in detached mode, map port 8080:8081
docker run -d -p 8080:8081 my-go-app

# List all Docker images
docker images

# Force remove Docker image by ID
docker image rm <IMAGE_ID> -f
````


### DOCKER CONTAINER
```bash
# List running containers
docker ps

# List all containers (running and stopped)
docker ps -a

# Kill a container
docker kill <Container_ID>

# Remove all stopped containers
docker container prune

# Stop a running container
docker stop <Container_ID>

# Remove a container
docker rm <Container_ID>

# Force remove a container
docker rm -f <Container_ID>
```

---

# Build & Test Tools
### Python
##### Version Check
```bash
py -0
python --version
```

##### Build Executable
```bash
# Single executable
pyinstaller --onefile main.py --name xxx

# Windowed app with resources
pyinstaller --noconfirm --onefile --windowed main.py \
    --name xxx \
    --add-data "notes/xxx.pdf;notes"
```

##### Run Tests
```bash
python -m unittest -v tests/test_xxx.py
```


### Golang
##### Build Executable
```bash
# Linux
GOOS=linux go build main.go

# macOS
GOOS=darwin go build main.go

# Windows
GOOS=windows go build main.go
```

##### Run Tests
```bash
go test         # Basic test
go test -v      # Verbose output

# Directory tests
go test ./calculation/ -v

# Specific test suite
go test ./calculation/ -run NameOfStruct -v

# Bypass cache
go test ./calculation/ -count=1 -run SqlTestSuite -v
```

---

# HTTP Tools
### Fake APIs
- **JSONPlaceholder**: `https://jsonplaceholder.typicode.com/`
- **JSON Server**: [`https://github.com/typicode/json-server`](https://github.com/typicode/json-server)
- **JSON-to-Go**: [`https://mholt.github.io/json-to-go/`](https://mholt.github.io/json-to-go/)


### JSON Server Setup
```bash
npm install -g json-server
```
> **Note**: Install Node.js from [https://nodejs.org/en/download/](https://nodejs.org/en/download/) if encountering issues


### Start JSON Server
```bash
json-server --watch db.json
```
> **Windows Fix**: Run `Set-ExecutionPolicy Unrestricted` if blocked