# PairDrop on AWS EC2 — Cloud File Sharing via Docker

Persoonlijk cloud-infrastructuurproject opgezet voor de afstudeurbeurs (maart 2025)


Projectoverzicht
Dit project omvat het opzetten van een zelfgehoste PairDrop-instantie op een AWS EC2-server, uitgerold via Docker-containerization. Het doel was het aantonen van praktische kennis over cloudinfrastructuur en containerization in een professionele context.
Tijdens de afstudeurbeurs werd het curriculum vitae via deze server rechtstreeks gedeeld met recruiters — zonder gebruik van externe diensten.

Gebruikte technologieën
TechnologieToepassingAWS EC2Virtuele cloudserver (Ubuntu)DockerContainerization van de PairDrop-applicatiePairDropOpen-source peer-to-peer bestandsdelingNginx (optioneel)Reverse proxy voor HTTPSSSHBeheer van de server op afstand

Architectuur
[Client browser]
      |
      v
[AWS EC2 Instance - Ubuntu]
      |
      v
[Docker Container: PairDrop]
      |
      v
[WebRTC peer-to-peer verbinding]

Opzet & configuratie
1. EC2-instantie aanmaken

AMI: Ubuntu Server 22.04 LTS
Instance type: t2.micro (gratis laag)
Security group: poort 22 (SSH), poort 80 en 443 (HTTP/HTTPS) openzetten

2. Docker installeren op de server
bashsudo apt update && sudo apt upgrade -y
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
3. PairDrop starten via Docker
bashdocker run -d \
  --name pairdrop \
  -p 3000:3000 \
  --restart unless-stopped \
  lscr.io/linuxserver/pairdrop:latest
4. Verbinden
Navigeer via de browser naar:
http://<jouw-ec2-publiek-ip>:3000

Resultaat

De server was tijdig operationeel voor de afstudeurbeurs in maart 2025.
Het CV werd via PairDrop rechtstreeks gedeeld met recruiters ter plaatse.
De opzet toont kennis van: cloudprovisioning, containerization, netwerkconfiguratie en serverbeheer.


Leerpunten

Praktische ervaring met AWS EC2 (provisioning, security groups, SSH-toegang)
Docker-containerization van een bestaande open-source applicatie
Netwerkconfiguratie in een cloudomgeving (poorten, firewall, publiek IP)
Inzicht in de voordelen van zelfgehoste oplossingen versus SaaS


Gerelateerde certificaten

Cloud Computing (behaald 2025)
AWS Essential Training (behaald 2025)


Auteur
Ahmed Takadoumi
Student Toegepaste Informatica — Systemen & Netwerken
Erasmushogeschool Brussel
