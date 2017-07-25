'''
version: '3'
services:
  watcher:
    container_name: watcher
    image: linuxserver/watcher
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - /app/watcher:/config
      - /app/watcher/posters:/app/watcher/static/images/posters
      - /data/downloads:/data/downloads
      - /data/media/movies:/data/media/movies
    environment:
      - PGID=1002
      - PUID=1001
      - TZ=Europe/London
'''