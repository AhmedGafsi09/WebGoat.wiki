

# **Wiki Documentation Technique - Pipeline DevSecOps WebGoat**

## 🚀 **Accès Rapide**
- **WebGoat** : [[Lien](http://20.151.79.23:31051/WebGoat)](http://20.151.79.23:31051/WebGoat)
- **Prometheus** : [[Lien](http://20.151.79.23:31090/)](http://20.151.79.23:31090)
- **Grafana** : [[Lien](http://20.151.79.23:31300/)](http://20.151.79.23:31300)
- **AlertManager** : [[Lien](http://20.151.79.23:31093/)](http://20.151.79.23:31093)

---

## 🏗️ **Infrastructure**

### **VM Azure**
- **Nom** : log8100-k8s-vm
- **IP** : 20.151.79.23
- **Configuration** : Single-node Kubernetes cluster
- **Version Kubernetes** : v1.29.0

### **Applications Déployées**
1. **WebGoat**
   - URL d'accès : http://20.151.79.23:31051/WebGoat
   - Namespace : `webgoat`
2. **Stack de Monitoring**
   - Prometheus, Grafana, AlertManager : surveillent la performance, les métriques système, et les alertes.

---

## 🔄 **Pipeline CI/CD**

### **CI Pipeline**
1. **Tests et Sécurité**
   - **SonarQube** : Analyse statique du code.
   - **Trivy** : Scan des vulnérabilités des conteneurs.
   - **Dependency Check** : Vérification des dépendances.

2. **Build et Tests**
   - **Compilation Maven** : Construction du code.
   - **Tests unitaires** : Vérification fonctionnelle.
   - **Image Docker** : Création et scan de l'image.

3. **Validation**
   - **Kubeconform** : Validation des configurations Kubernetes.
   - **OWASP ZAP** : Tests dynamiques de sécurité.
   - **Approbation Manuelle** : Validation avant déploiement.

### **CD Pipeline**
1. **Déploiement d'Infrastructure**
   - Configuration avec Terraform pour déployer AKS.
   - Gestion des ressources (RBAC, namespaces, quotas).

2. **Déploiement Applicatif**
   - WebGoat déployé dans le namespace dédié.
   - Monitoring et alerting configurés.

---

## 📊 **Monitoring**

### **Stack de Surveillance**
- **Prometheus** : Collecte des métriques (CPU, mémoire, réseau).
- **Grafana** : Dashboards personnalisés pour visualiser les données.
- **AlertManager** : Notifications basées sur des règles.
- **Discord** : Notifications via webhook (budgets Azure, alertes système).

### **Captures d'Écran**
Ajoutez ici des captures des dashboards Prometheus, Grafana et des notifications Discord.

---

## 💰 **Coûts et Ressources**

### **Suivi et Notifications des Coûts**
- Configuration d’un budget Azure pour surveiller les dépenses.
- Intégration des notifications via Discord webhook pour les alertes financières.

### **Quotas et Optimisation**
- Quotas définis par namespace pour limiter l’usage CPU et mémoire.
- Autoscaling activé pour les déploiements critiques.

---

## 📖 **Guides d’Utilisation**

### **Accès Infrastructure**
1. **Connexion à la VM** :
   ```bash
   ssh azureuser@20.151.79.23
   ```
2. **Vérification du Cluster Kubernetes** :
   ```bash
   kubectl get nodes
   kubectl get pods -A
   ```

### **Déploiement WebGoat**
1. Configurez le fichier Kubeconfig.
2. Appliquez les manifestes Kubernetes pour WebGoat.
3. Accédez à l’application via l’URL publique.

### **Dépannage Commun**
1. **CI/CD**
   - Erreurs de build : vérifiez les logs dans GitHub Actions.
   - Tests échoués : corrigez les dépendances ou le code.

2. **Kubernetes**
   - Pods en échec : utilisez `kubectl describe pod <POD>` pour diagnostiquer.
   - Configurations invalides : corrigez les fichiers YAML et réappliquez.

---

## 📚 **Références**
1. [[Documentation Kubernetes](https://kubernetes.io/docs/home/)](https://kubernetes.io/docs/home/)
2. [[Documentation GitHub Actions](https://docs.github.com/en/actions)](https://docs.github.com/en/actions)
3. [[Documentation Prometheus](https://prometheus.io/docs/introduction/overview/)](https://prometheus.io/docs/introduction/overview/)
4. [[Documentation Azure](https://learn.microsoft.com/en-us/azure/)](https://learn.microsoft.com/en-us/azure/)
