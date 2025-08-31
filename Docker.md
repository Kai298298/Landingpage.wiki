# Docker Hub Login
docker login

# Image taggen und pushen
docker tag strapi-frontend:latest deinusername/strapi-frontend:latest
docker push deinusername/strapi-frontend:latest

# Container mit Docker Hub Image starten
az container create \
  --resource-group meineResourceGroup \
  --name salestoolfrontend \
  --image deinusername/strapi-frontend:latest \
  --dns-name-label meincontainerlabel \
  --ports 80 \
  --os-type Linux \
  --cpu 1 \
  --memory 1.5