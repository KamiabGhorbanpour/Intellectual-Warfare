# Intellectual Warfare - Render Deployment

This folder is ready to upload to GitHub and deploy as a Render Web Service.

## Files you need in the GitHub repository

Keep these files in the root of the repo:

- app.py
- requirements.txt
- render.yaml
- all agent PNG files, beside app.py
- The Azadikhah Cards/ folder
- The IRGC cards/ folder

The folder names must stay exactly:

- The Azadikhah Cards
- The IRGC cards

## Render setup

Recommended path:

1. Create a GitHub repository.
2. Upload everything listed above.
3. In Render, choose New > Blueprint.
4. Connect the GitHub repository.
5. Render will read render.yaml and create the web service.
6. After deployment, open the public onrender.com URL.

The app saves game state to /var/data through DATA_DIR. The render.yaml file attaches a persistent disk at /var/data.

## Important notes

- The persistent disk is needed if you want the SQLite save file and public JSON history to survive restarts/redeploys.
- Render persistent disks require a paid web service.
- The game is public to anyone with the URL. Share the link only with your players unless you add authentication later.

## Manual Render settings, if you do not use Blueprint

Service type: Web Service
Runtime: Python
Build command: pip install -r requirements.txt
Start command: python app.py
Environment variable: DATA_DIR=/var/data
Persistent disk mount path: /var/data
Persistent disk size: 1 GB
