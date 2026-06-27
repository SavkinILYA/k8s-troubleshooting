# Домашнее задание к занятию «Troubleshooting» САВКИН ИН

---

## Задание. Устранить неисправности при деплое приложения

### Установка приложения

```bash
kubectl create namespace web
kubectl create namespace data
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```

### Выявление проблемы

После установки поды web-consumer не запускаются:

```bash
kubectl get pods -n web
kubectl describe pod -n web -l app=web-consumer
```

![Ошибки подов](img/1.png)

**Обнаружены две проблемы:**

**Проблема 1 — ImagePullBackOff:**
Образ `radial/busyboxplus:curl` недоступен для скачивания. Kubernetes не может получить образ из Docker Hub.

**Проблема 2 — Неправильное DNS-имя сервиса:**
В команде контейнера используется `curl auth-db`, но сервис `auth-db` находится в namespace `data`, а `web-consumer` в namespace `web`. При обращении к сервису из другого namespace необходимо использовать полное DNS-имя:
```
auth-db.data.svc.cluster.local
```

### Исправление

Патчим deployment — меняем образ на доступный и исправляем DNS-имя:

```bash
kubectl patch deployment -n web web-consumer --patch '{
  "spec": {
    "template": {
      "spec": {
        "containers": [{
          "name": "busybox",
          "image": "curlimages/curl",
          "command": ["sh", "-c", "while true; do curl auth-db.data.svc.cluster.local; sleep 5; done"]
        }]
      }
    }
  }
}'
```

**Что сделано:**
- Заменён образ `radial/busyboxplus:curl` на `curlimages/curl` — доступный аналог
- Исправлено DNS-имя сервиса с `auth-db` на `auth-db.data.svc.cluster.local`

### Демонстрация решения

```bash
kubectl get pods -n web
kubectl logs -n web deploy/web-consumer
```

![Поды запущены, Логи — успешные запросы к auth-db](img/2.png)

web-consumer успешно подключается к auth-db и получает ответы от nginx каждые 5 секунд.
