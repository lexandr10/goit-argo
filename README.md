# goit-argo — GitOps репозиторій


У цьому репозиторії лежать Kubernetes/Helm артефакти, які підхоплює ArgoCD із кластера.


## Структура
- namespaces/infra-tools/ns.yaml — namespace із встановленим ArgoCD
- namespaces/application/ns.yaml — цільовий namespace для MLflow
- namespaces/application/nginx.yaml — демонстраційний деплой NGINX (можна видалити)
- values/mlflow-values.yaml — overrides для Helm‑чарту MLflow
- application.yaml — ArgoCD Application (див. інструкцію нижче)


## Як підключити MLflow через ArgoCD Application
1. Створіть `application.yaml` із посиланням на Helm‑репозиторій MLflow (наприклад, Bitnami).
2. Підтягніть values з `values/mlflow-values.yaml` через `spec.source.helm.valueFiles`.
3. Закомітьте в main — ArgoCD підхопить автоматично.