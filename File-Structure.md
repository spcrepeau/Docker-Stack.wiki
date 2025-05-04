# Permissions
The docker_user and docker_group must be granted recursive full control permissions at the root of the data and docker folders.
# Data folder
* media
  * anime
  * books
  * emulation
  * movies
  * movies-4K
  * music
  * tv
  * tv-kids
* trash
  * lidarr
  * radarr
  * rdarr-4K
  * sonarr
  * sonarr-anime
* usenet
  * completed
    * anime
    * books
    * misc
    * movies
    * movies-4K
    * music
    * tv
  * intermediate
  * nzb
  * scripts
# Docker folder
* .env
* container_management/
  * docker-compse.yaml
  * .env (simlinked to ../.env)
  * watchtower/
  * socket-proxy-watchtower/
* general_apps/
  * docker-compse.yaml
  * .env (simlinked to ../.env)
  * heimdall/
  * librespeed/
  * organizr/
  * theme-park/
* media_app/
  * docker-compse.yaml
  * .env (simlinked to ../.env)
  * calibre/
  * calibre-web/
  * romm/
  * romm-db/
  * secrets/
    * romm_IGDBClientID.txt
    * romm_IGDBClientSecret.txt
    * romm_RommAuthSecretKey.txt
    * romm_SteamGrimDBAPIKey.txt
    * romm-db_MySQLPassword.txt
* media_manangement/
  * docker-compse.yaml
  * .env (simlinked to ../.env)
  * lidarr/
  * overseer/
  * prowlarr/
  * radarr/
  * radarr-4K/
  * recyclarr/
    * recyclarr.yaml
    * secrets.yaml
    * includes/
      * sonarr.yaml
      * radarr.yaml
  * sabnzbd/
  * sonarr/
  * sonarr-anime/
* network_apps/
  * docker-compse.yaml
  * .env (simlinked to ../.env)
  * pihole/
  * secrets/
    * pihole_WebServerAPIPassword.txt
* plex_apps/
  * docker-compse.yaml
  * .env (simlinked to ../.env)
  * kometa/
    * config.yaml
    * .env
  * plexautolanguages/
    * config.yaml
  * tautulli/
  * wizarr/