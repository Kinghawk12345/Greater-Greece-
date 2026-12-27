# Greater Greece

A static browser strategy game with a campaign layer and fictional cinematic
engagement scenes. The portable source export is
[`Greater-Greece-2024-v6-source.zip`](Greater-Greece-2024-v6-source.zip).

To run locally, extract the archive and serve its `dist` directory:

```sh
unzip -o Greater-Greece-2024-v6-source.zip
python3 -m http.server 8000 --directory dist
```

Open `http://localhost:8000`. The game has no build step or package manager.
