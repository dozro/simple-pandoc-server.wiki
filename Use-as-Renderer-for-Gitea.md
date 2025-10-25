# Use as Renderer for Gitea

If you use Gitea with docker compose, you can add this render like following:

```yml
services:
   pandoc:
    image: ghcr.io/dozro/simple-pandoc-server:main
    restart: unless-stopped
```

You need to make the pandoc server reachable for your Gitea server. If you don't want to make the pandoc server publicly reachable configure the networking of your compose accordingly.   
It is recommended to not make this server publicly reachable.

## In the Gitea Config

You also need to configure the rendering in your Gitea Serverconfig accordingly.

For example:

```ini
[markup.tex]
ENABLED = true
FILE_EXTENSIONS = .tex
IS_INPUT_FILE = true
RENDER_COMMAND = /scripts/tex.sh
```

The script should look something like the following

```sh
#!/bin/bash

INPUT="$*"

/usr/bin/curl -i -X POST -H "Content-Type: multipart/form-data" -F "file=@$INPUT" http://pandoc:3030/parse/latex/toHtml/raw
```