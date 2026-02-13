#  Bienvenue sur le Wiki de SchoolTrack

Bienvenue sur la documentation officielle du projet **SchoolTrack**, développé dans le cadre d'un Travail de Fin d'Études (TFE) en Bachelier en Technologies de l'Informatique à l'EPHEC (Louvain-la-Neuve).

##  Qu'est-ce que SchoolTrack ?

**SchoolTrack** est un système de gestion automatisée et connectée des présences scolaires, spécialement conçu pour les voyages et activités extra-muros. 

Il répond à un besoin critique exprimé par les enseignants : **faciliter la prise de présence, éviter les oublis d'élèves, et disposer d'un historique horodaté même sans connexion Internet**. 

Le système repose sur deux piliers :
1. **Des badges hybrides (QR Code + NFC NTAG213) :** Attribués aux élèves pour une identification unique, universelle et ultra-rapide (< 1 seconde).
2. **Une application mobile "Offline-First" (Flutter PWA) :** Permettant aux enseignants de scanner les badges de manière fluide, avec une synchronisation automatique vers un serveur central dès qu'une connexion réseau est retrouvée.

##  Valeur ajoutée et points forts
* **Zéro papier :** Remplacement des listes de présence papier chronophages (gain de temps estimé à 70%)[cite: 3].
* **Sécurité renforcée :** Alertes d'élèves manquants par checkpoints et mode d'urgence "élève perdu" (géolocalisation Bluetooth LE).
* [cite_start]**Conformité RGPD stricte :** Aucune donnée personnelle sur les badges (UID uniquement), chiffrement de bout en bout (AES-256 et TLS 1.3), et hébergement local.
* **Haute Disponibilité :** Architecture résiliente avec reverse proxy (Traefik) et instances FastAPI scalables.

---
*Naviguez dans le menu latéral pour découvrir l'architecture technique, les guides d'installation, le journal des sprints et les détails de conformité.*