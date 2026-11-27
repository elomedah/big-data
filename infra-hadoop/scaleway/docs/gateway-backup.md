# Gateway de secours — bascule manuelle

`gateway-backup` reprend le dimensionnement, les services et les comptes de
`gateway`, avec une IP publique distincte. Elle reste démarrée pour le secours.

## 1. Créer et configurer

Dans les variables Terraform habituelles, ajouter `gateway_backup_enabled = true`.
Depuis `infra-hadoop/scaleway/terraform`, conserver le même état et les mêmes
paramètres que le cluster en ligne :

```bash
terraform plan -out=gateway-backup.tfplan
terraform show gateway-backup.tfplan
# Vérifier qu'aucune machine existante n'est remplacée ou supprimée.
terraform apply gateway-backup.tfplan
terraform output -raw ansible_inventory > ../ansible/inventory.ini
terraform output gateway_backup_public_ip
```

Sur le bastion, utiliser plutôt la sortie `bastion_ansible_inventory` et y
copier le projet à jour. Depuis le répertoire Ansible :

```bash
ansible-playbook -i inventory.ini site.yml --limit gateway-backup -e student_school=iris
```

Remplacer `iris` par l'école concernée (`iris`, `ensitech`, `efrei`).
Ne pas désactiver `gateway_backup_enabled` après création : cela supprimerait le secours.

## 2. Synchroniser régulièrement

Les comptes doivent exister sur les deux gateways. Suspendre les écritures
étudiantes et Hive pendant la copie ; ne pas utiliser le secours en parallèle.
Depuis le répertoire Ansible :

```bash
ansible-playbook -i inventory.ini sync-gateway-backup.yml -e student_school=iris
```

La commande copie les fichiers de l'école et du professeur, ainsi que le catalogue
Hive. Elle exclut `.ssh` et `.cache`, conserve les fichiers absents du principal
et interrompt Hive sur le secours. Pour plusieurs écoles, la lancer successivement.

Les anciennes données du secours sont conservées sous
`/var/backups/gateway-recovery/before-sync-*` ; prévoir de l'espace et les purger
après validation. Le dernier succès figure dans `/var/lib/gateway-backup-last-sync`.
Vérifier un fichier étudiant et le catalogue avec Beeline. En cas d'échec, vérifier
les sauvegardes et les services Hive avant de reprendre.

## 3. Basculer en cas de panne

1. Isoler le principal s'il répond encore, puis communiquer l'IP de secours.
2. Utiliser cette IP pour SSH et les interfaces web (`8088`, `9870`, `19888`, `18080`).
   Certains liens YARN peuvent nécessiter de remplacer l'ancienne IP.
3. Vérifier l'accès HDFS, YARN, les fichiers et le catalogue Hive avant la reprise.
4. **Ne plus lancer la synchronisation principal → secours après la bascule.**
   Avant tout retour au principal, y réconcilier les données récentes du secours.

HDFS est partagé ; les données locales ne sont à jour qu'à la dernière copie.
Les sessions SSH et les données Grafana/Prometheus ne sont pas reprises.
Le master et la zone Scaleway restent communs aux deux gateways.
