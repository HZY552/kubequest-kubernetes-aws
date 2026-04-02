# Infrastructure KubeQuest — Groupe 50

## Informations des nœuds AWS

| Nœud | Rôle | IP Publique | IP Privée |
|------|------|-------------|-----------|
| node-1 (`ec2-group-50-node-1`) | Plan de contrôle Kubernetes | 0.0.0.0 | 10.2.50.23 |
| node-2 (`ec2-group-50-node-2`) | Nœud Worker | 0.0.0.0 | 10.2.50.190 |
| node-3 (`ec2-group-50-node-3`) | Contrôleur Ingress | 0.0.0.0 | 10.2.50.90 |
| node-4 (`ec2-group-50-node-4`) | Monitoring (Prometheus/Grafana/Loki) | 0.0.0.0 | 10.2.50.113 |

## Accès SSH

- **Clé privée** : stockée dans AWS Systems Manager Parameter Store
  - Chemin : `/kubequest/group-50/ssh-private-key`
  - ARN : `arn:aws:ssm:eu-central-1:649966626926:parameter/kubequest/group-50/ssh-private-key`
- **Région AWS** : `eu-central-1`
- **Utilisateur SSH** : `ec2-user`
- **OS** : Amazon Linux 2023

### Commande de connexion

```bash
# Récupérer la clé depuis SSM (depuis AWS CloudShell)
aws ssm get-parameter \
  --name "/kubequest/group-50/ssh-private-key" \
  --with-decryption \
  --query "Parameter.Value" \
  --output text > ~/.ssh/kubequest.pem
chmod 400 ~/.ssh/kubequest.pem

# Connexion aux nœuds
ssh -i ~/.ssh/kubequest.pem ec2-user@0.0.0.0  # node-1 (control plane)
ssh -i ~/.ssh/kubequest.pem ec2-user@0.0.0.0    # node-2 (worker)
ssh -i ~/.ssh/kubequest.pem ec2-user@0.0.0.0     # node-3 (ingress)
ssh -i ~/.ssh/kubequest.pem ec2-user@0.0.0.0   # node-4 (monitoring)
```

## Remarques importantes

- Les machines s'éteignent automatiquement chaque nuit — les redémarrer manuellement depuis la console AWS avant chaque session de travail.
- Les IP publiques **peuvent changer** à chaque redémarrage — toujours vérifier dans la console AWS.
- Les IP privées (`10.2.50.x`) sont stables et utilisées pour la communication interne du cluster.

## État d'avancement

- [x] Nœuds AWS démarrés et accessibles
- [ ] Installation de kubeadm / kubelet / kubectl sur tous les nœuds
- [ ] Initialisation du cluster Kubernetes (node-1)
- [ ] Jonction des nœuds worker (node-2, node-3, node-4)
- [ ] Installation du plugin réseau (Calico)
- [ ] Installation de nginx-ingress
- [ ] Installation de kube-prometheus (monitoring)
- [ ] Installation de Loki (logs)
- [ ] Déploiement de l'application Laravel (Helm Chart)
- [ ] Configuration GitOps (Kustomize / ArgoCD)
