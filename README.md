# TP Trivy - Test de vulnérabilités

Ce repo contient volontairement des dépendances vulnérables pour tester Trivy.

## Dépendances vulnérables (intentionnelles)

- `lodash@4.17.15` - Prototype pollution (CVE-2020-8203, CVE-2021-23337)
- `express@4.17.0` - Plusieurs vulnérabilités dans les dépendances
- `axios@0.21.0` - ReDoS et SSRF (CVE-2021-3749, CVE-2025-27152)

## Test local

```bash
# Scanner le projet
trivy fs .

# Filtrer par sévérité
trivy fs . --severity HIGH,CRITICAL

# Générer un rapport JSON
trivy fs . -f json -o trivy-report.json
```

## Résultats attendus

Trivy devrait détecter environ 19 vulnérabilités dont 10 HIGH.

## Lien avec le cours DevSecOps

Ce repo fait partie du Module 4 - Supply Chain Security (ENI Nantes).
