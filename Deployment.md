Perfekt! Hier ist eine vollständige Schritt-für-Schritt-Anleitung mit allen Befehlen, die du brauchst, um deinen Docker Container in Azure zu deployen:

## 🚀 Komplette Anleitung: Docker Container in Azure deployen

### **Schritt 1: Docker Image bauen und zu Docker Hub pushen**

```bash
# In den frontend-Ordner wechseln
cd frontend

# Docker Image bauen
docker build -t strapi2-frontend .

# Image mit deinem Docker Hub Username taggen
docker tag strapi2-frontend:latest iak22/strapi2-frontend:latest

# Bei Docker Hub einloggen (falls noch nicht geschehen)
docker login

# Image zu Docker Hub pushen
docker push iak22/strapi2-frontend:latest
```

### **Schritt 2: Azure-Ressourcen erstellen**

```bash
# Bei Azure einloggen
az login

# Neue Ressourcengruppe erstellen
az group create --name strapi2-frontend-rg --location germanywestcentral

# App Service Plan erstellen (B1 Basic für günstige Kosten)
az appservice plan create --name strapi2-frontend-plan --resource-group strapi2-frontend-rg --location germanywestcentral --sku B1 --is-linux
```

### **Schritt 3: Web App mit Docker Container erstellen**

```bash
# Web App erstellen
az webapp create --resource-group strapi2-frontend-rg --plan strapi2-frontend-plan --name strapi2-frontend-webapp --deployment-container-image-name iak22/strapi2-frontend:latest

# Docker Image konfigurieren
az webapp config container set --name strapi2-frontend-webapp --resource-group strapi2-frontend-rg --docker-custom-image-name iak22/strapi2-frontend:latest

# Web App neu starten
az webapp restart --name strapi2-frontend-webapp --resource-group strapi2-frontend-rg
```

### **Schritt 4: Status überprüfen**

```bash
# Web App URL anzeigen
az webapp show --name strapi2-frontend-webapp --resource-group strapi2-frontend-rg --query "defaultHostName" --output tsv

# Web App testen
curl -I https://strapi2-frontend-webapp.azurewebsites.net
```

## 📝 **Wichtige Hinweise:**

### **Voraussetzungen:**
- Docker Desktop installiert und läuft
- Azure CLI installiert (`az`)
- Docker Hub Account (Username: `iak22`)
- Azure Subscription

### **Kosten:**
- **B1 Basic Plan**: ~€12-15/Monat
- **Ressourcengruppe**: Kostenlos
- **Web App**: Im Plan inbegriffen

### **URL deiner Anwendung:**
```
https://strapi2-frontend-webapp.azurewebsites.net
```

### **Falls etwas schiefgeht:**

```bash
# Alle Ressourcen löschen
az group delete --name strapi2-frontend-rg --yes

# Neustart der Web App
az webapp restart --name strapi2-frontend-webapp --resource-group strapi2-frontend-rg

# Logs anzeigen
az webapp log tail --name strapi2-frontend-webapp --resource-group strapi2-frontend-rg
```

## �� **Warum diese Methode funktioniert:**

1. **Azure App Service** ist zuverlässiger als Container Instances
2. **Linux-basierte Container** werden besser unterstützt
3. **Automatische Skalierung** von 1-3 Instanzen
4. **Einfache Verwaltung** über Azure Portal oder CLI

Mit diesen Befehlen kannst du deine Anwendung jederzeit neu deployen! 🚀