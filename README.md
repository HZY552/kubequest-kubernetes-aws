
---

## Ma contribution (Zeyu HOU)

Projet d'équipe Epitech (avril – juillet 2026). Mes commits portent sur :

- **Mise en place du cluster** : bootstrap du cluster multi-nœuds, scripts d'installation et de vérification (Bash et PowerShell), installation du Kubernetes Dashboard et génération de kubeconfig.
- **Sécurité** :
  - secrets sortis de docker-compose et des ConfigMaps, injectés via des Secrets Kubernetes ;
  - image Docker non-root et allégée, chart Helm aligné sur le port 8080 ;
  - durcissement applicatif Laravel et mitigation de la CVE-2024-52301 (`register_argc_argv=Off`) ;
  - audit de sécurité PHP.
- **Observabilité** : endpoints `/metrics`, `/api/health`, `/api/ready`, checklist et vérification du monitoring.
- **Démo** : script de démonstration « chaos » pour la soutenance.
- **Documentation** : journal technique du projet.
