# Домашнее задание к занятию «Настройка приложений и управление доступом в Kubernetes - Викторов Михаил»

## **Задание 1: Работа с ConfigMaps**
### **Задача**
Развернуть приложение (nginx + multitool), решить проблему конфигурации через ConfigMap и подключить веб-страницу.

### **Шаги выполнения**
1. **Создать Deployment** с двумя контейнерами
   - `nginx`
   - `multitool`
3. **Подключить веб-страницу** через ConfigMap
4. **Проверить доступность**

### **Что сдать на проверку**
- Манифесты:
  - `deployment.yaml`
  - `configmap-web.yaml`
- Скриншот вывода `curl` или браузера

---
## **Задание 2: Настройка HTTPS с Secrets**  
### **Задача**  
Развернуть приложение с доступом по HTTPS, используя самоподписанный сертификат.

### **Шаги выполнения**  
1. **Сгенерировать SSL-сертификат**
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=myapp.example.com"
```
2. **Создать Secret**
3. **Настроить Ingress**
4. **Проверить HTTPS-доступ**

### **Что сдать на проверку**  
- Манифесты:
  - `secret-tls.yaml`
  - `ingress-tls.yaml`
- Скриншот вывода `curl -k`

---
## **Задание 3: Настройка RBAC**  
### **Задача**  
Создать пользователя с ограниченными правами (только просмотр логов и описания подов).

### **Шаги выполнения**  
1. **Включите RBAC в microk8s**
```bash
microk8s enable rbac
```
2. **Создать SSL-сертификат для пользователя**
```bash
openssl genrsa -out developer.key 2048
openssl req -new -key developer.key -out developer.csr -subj "/CN={ИМЯ ПОЛЬЗОВАТЕЛЯ}"
openssl x509 -req -in developer.csr -CA {CA серт вашего кластера} -CAkey {CA ключ вашего кластера} -CAcreateserial -out developer.crt -days 365
```
3. **Создать Role (только просмотр логов и описания подов) и RoleBinding**
4. **Проверить доступ**

### **Что сдать на проверку**  
- Манифесты:
  - `role-pod-reader.yaml`
  - `rolebinding-developer.yaml`
- Команды генерации сертификатов
- Скриншот проверки прав (`kubectl get pods --as=developer`)

---
## Шаблоны манифестов с учебными комментариями
### **1. Deployment с ConfigMap (nginx + multitool)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        volumeMounts:
        - name: nginx-config # ПОДКЛЮЧЕНИЕ ConfigMap
          mountPath: /etc/nginx/conf.d
      volumes:
      - name: nginx-config
        configMap:
          name: nginx-config # УКАЖИТЕ имя созданного ConfigMap
```
### **2. ConfigMap для веб-страницы**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-content # ИЗМЕНИТЕ: Укажите имя ConfigMap
  namespace: default # ОПЦИОНАЛЬНО: Укажите namespace, если не default
data:
  # КЛЮЧЕВОЙ МОМЕНТ: index.html будет подключен как файл
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
      <title>Страница из ConfigMap</title> # ИЗМЕНИТЕ: Заголовок страницы
    </head>
    <body>
      <h1>Привет от Kubernetes!</h1> # ДОБАВЬТЕ: Свой контент страницы
    </body>
    </html>
```

### **3. Secret для TLS-сертификата**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: tls-secret # ИЗМЕНИТЕ при необходимости
type: kubernetes.io/tls
data:
  tls.crt: # ЗАМЕНИТЕ на base64-код сертификата (cat tls.crt | base64 -w 0)
  tls.key: # ЗАМЕНИТЕ на base64-код ключа (cat tls.key | base64 -w 0)
```
### **4. Role для просмотра подов**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-viewer # ИЗМЕНИТЕ: Название роли
  namespace: default # ВАЖНО: Role работает только в указанном namespace
rules:
- apiGroups: [""] # КЛЮЧЕВОЙ МОМЕНТ: "" означает core API group
  resources: # РАЗРЕШЕННЫЕ РЕСУРСЫ:
    - pods # Доступ к просмотру подов
    - pods/log # Доступ к логам подов
  verbs: # РАЗРЕШЕННЫЕ ДЕЙСТВИЯ:
    - get # Просмотр отдельных подов
    - list # Список всех подов
    - watch # Мониторинг изменений
    - describe # Просмотр деталей
# ДОПОЛНИТЕЛЬНО: Можно добавить больше правил для других ресурсов
```
---

## Решение

## Задание 1: Работа с ConfigMaps

- [deployment.yaml](manifests/deployment.yaml) - Deployment и Service `web-app`.
- [configmap-web.yaml](manifests/configmap-web.yaml) - HTML и порты multitool.

В Поде `web-app` nginx слушает `80`, а multitool получает из ConfigMap порты `8080` и `8443`. Контейнеры используют общую сеть Пода, поэтому разные порты устраняют конфликт. Из того же ConfigMap ключ `index.html` смонтирован в каталог `/usr/share/nginx/html` nginx как файл. Запрос из multitool через Service `web-app` вернул HTTP `200` и страницу «Привет от Kubernetes!». [Документация Kubernetes о ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/)

![ConfigMap, два готовых контейнера и вывод curl](shots/01-configmap.png)

## Задание 2: Настройка HTTPS с Secrets

- [secret-tls.yaml](manifests/secret-tls.yaml) - шаблон Secret типа `kubernetes.io/tls`.
- [ingress-tls.yaml](manifests/ingress-tls.yaml) - Ingress Traefik для `myapp.example.com`.

Сгенерировал самоподписанный сертификат RSA на 365 дней. В `subjectAltName` указал `DNS:myapp.example.com`. Значения для `tls.crt` и `tls.key` подставляются при создании Secret. [Документация Kubernetes о TLS Secret](https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets)

```bash
umask 077
work=$(mktemp -d)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout "$work/tls.key" -out "$work/tls.crt" \
  -subj '/CN=myapp.example.com' \
  -addext 'subjectAltName=DNS:myapp.example.com'

TLS_CERT_BASE64=$(base64 -w0 "$work/tls.crt") \
TLS_KEY_BASE64=$(base64 -w0 "$work/tls.key") \
  envsubst '${TLS_CERT_BASE64} ${TLS_KEY_BASE64}' < manifests/secret-tls.yaml \
  | kubectl -n k8s-config-rbac create -f -
kubectl -n k8s-config-rbac apply -f manifests/ingress-tls.yaml
```

Traefik использует `tls-secret` и передаёт запросы к Service `web-app`. `curl --resolve` направил имя `myapp.example.com` на адрес учебной ВМ. Запрос с `curl -k` вернул HTTP `200` и страницу из ConfigMap. Повторный запрос с `--cacert tls.crt` подтвердил проверку сертификата с кодом `0` и снова вернул HTTP `200`.

![TLS Secret, Ingress и два результата проверки HTTPS](shots/02-tls.png)

## Задание 3: Настройка RBAC

- [role-pod-reader.yaml](manifests/role-pod-reader.yaml) - `get` и `list` для `pods`, `get` для `pods/log`.
- [rolebinding-developer.yaml](manifests/rolebinding-developer.yaml) - привязка роли к пользователю `developer` в `k8s-config-rbac`.

RBAC уже действует в учебном K3s. Создал закрытый ключ и запрос с `CN=developer`. Кластер подписал запрос через `kubernetes.io/kube-apiserver-client` после утверждения администратором. Для теста запросил сертификат на 24 часа. [Документация Kubernetes о CertificateSigningRequest](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#kubernetes-signers)

```bash
umask 077
work=$(mktemp -d)
openssl genrsa -out "$work/developer.key" 2048
openssl req -new -key "$work/developer.key" \
  -out "$work/developer.csr" -subj '/CN=developer'

kubectl apply -f - <<EOF_CSR
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: netology-developer
spec:
  request: $(base64 -w0 "$work/developer.csr")
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
    - client auth
EOF_CSR
kubectl certificate approve netology-developer
kubectl wait --for=jsonpath='{.status.certificate}' csr/netology-developer --timeout=30s
kubectl get csr netology-developer -o jsonpath='{.status.certificate}' \
  | base64 -d > "$work/developer.crt"
```

Команда `kubectl get pods --as=developer` подтвердила доступ к списку Подов. Затем выполнил запросы через отдельный kubeconfig с выданным сертификатом. `kubectl auth whoami` показал пользователя `developer`. Для описания использовал `--show-events=false`, поэтому роли достаточно `get` для Пода без доступа к событиям. Запросы списка Secret и Подов в `default` вернули `Forbidden`, а проверка права удаления Подов - `no`. [Документация Kubernetes о RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

![Выпуск клиентского сертификата и проверка разрешённых и запрещённых действий](shots/03-rbac.png)
