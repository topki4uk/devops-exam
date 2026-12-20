# 12. Kubernetes и эксплуатация базы данных

Вопросы 1–8. Kubernetes-ответы строятся как «кто за что отвечает →
что смотрю командой → что это доказывает». По базе данных — «что именно
защищает механизм и где его граница».

---

### 1. Задачи Pod, Deployment и Service

**Коротко.** Pod — минимальная единица запуска: один или несколько
контейнеров с общей сетью и томами. Deployment управляет подами через
ReplicaSet: держит нужное число реплик, делает rolling update и хранит
историю ревизий. Service даёт подами стабильный адрес и балансировку,
выбирая их по labels.

**Как работает.**
- **Pod** — эфемерная сущность: удалили под, его IP пропал. Внутри пода
  контейнеры видят друг друга через `localhost` и делят один network
  namespace.
- **Deployment** описывает желаемое состояние (`replicas`, шаблон пода).
  Контроллер создаёт ReplicaSet, тот — поды; при обновлении образа
  поднимается новый ReplicaSet, поды заменяются постепенно
  (`maxSurge`/`maxUnavailable`). Старые ReplicaSet остаются для
  `rollout undo` (по умолчанию хранится 10 ревизий).
- **Service** — виртуальный IP (ClusterIP) и DNS-имя, за которым стоят
  endpoints. kube-proxy (iptables/IPVS) или eBPF-датаплейн CNI
  раскидывает трафик на поды, прошедшие readiness. Типы: ClusterIP (внутри), NodePort (порт на каждом узле),
  LoadBalancer (внешний балансировщик облака).

**Что делать / команда.**

```bash
kubectl get pods,deploy,svc -o wide
kubectl describe deploy <name>          # стратегия, ревизия, события
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
kubectl rollout status deploy/<name>
```

**Порядок проверки.** `get pods` (есть ли поды и Ready) → `get svc` и
`endpointslices` (попал ли под в Service) → `describe` (события и
причина).

**Граница.** Deployment не хранит состояние: для БД и «липких» сервисов
нужен StatefulSet со стабильными именами и PVC. Service балансирует
L4-соединения и не умеет маршрутизировать по URL — это задача Ingress.
Service не «проверяет» приложение: за него это делает readiness probe.

---

### 2. Readiness probe vs liveness probe

**Коротко.** Readiness отвечает на вопрос «можно ли слать трафик»: при
провале под убирают из endpoints Service, но не перезапускают. Liveness
отвечает «жив ли контейнер»: при провале kubelet перезапускает контейнер
по restartPolicy.

**Как работает.**
- Обе пробы — периодические проверки (`httpGet`, `tcpSocket`, `exec`,
  `grpc`) с параметрами `initialDelaySeconds`, `periodSeconds`,
  `timeoutSeconds`, `failureThreshold`, `successThreshold`.
- **Readiness fail** → под остаётся Running, но `READY 0/1` и трафик на
  него не идёт. Это штатный режим: приложение греется, перегружено,
  потеряло БД.
- **Liveness fail** → kubelet убивает контейнер и запускает заново; при
  повторных падениях растёт счётчик RESTARTS и появляется
  `CrashLoopBackOff`.
- **Startup probe** даёт медленно стартующему приложению время, не
  трогая liveness.

**Что делать / команда.**

```bash
kubectl get pods                 # колонка READY и RESTARTS
kubectl describe pod <pod>       # Events: Readiness/Liveness probe failed
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].ready}'
```

**Порядок проверки.** `READY 0/1` при Running → смотреть readiness;
растущий RESTARTS → смотреть liveness и `kubectl logs --previous`.

**Граница.** Liveness, проверяющая внешнюю зависимость (БД, соседний
сервис), при аварии зависимости перезапускает все поды — каскадный сбой.
Проба должна проверять сам процесс, а не его окружение. Readiness не
лечит приложение: она только убирает трафик.

---

### 3. ConfigMap и Secret: зачем и почему base64 — не шифрование

**Коротко.** ConfigMap хранит несекретную конфигурацию, Secret — те же
данные для секретов (пароли, токены, ключи). Оба подставляются в под как
переменные окружения или файлы. Base64 — это кодирование, а не
шифрование: любой, кто может прочитать Secret, декодирует его одной
командой.

**Как работает.**
- ConfigMap и Secret — объекты API в namespace; под получает их при
  старте (env) или монтирует как том. Изменение ConfigMap не
  перезапускает под автоматически (для env — вообще не подхватится без
  рестарта).
- Secret в API хранится в base64, потому что поле бинарное. Защищают
  его не кодирование, а: RBAC (кто может `get secrets`), TLS до
  apiserver, шифрование etcd at rest (включается отдельно, по умолчанию
  в «ванильном» кластере данные лежат в etcd в открытом виде) и
  внешние хранилища (Vault, External Secrets).
- Манифест Secret в Git с base64-значением — это утечка: значение
  читается тривиально.

**Что делать / команда.**

```bash
kubectl create configmap app-config --from-file=app.yaml
kubectl create secret generic db --from-literal=password='...'
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d
kubectl auth can-i get secrets -n prod
```

**Порядок проверки.** Есть ли объект в нужном namespace → смонтирован
ли он в под (`describe pod`, `exec ... env`) → кто имеет доступ
(`kubectl auth can-i`).

**Граница.** Secret не даёт версионирования, ротации и аудита доступа
сам по себе; «secret в base64» в репозитории — типичная ошибка. Для
реальных секретов — внешнее хранилище и синхронизация, а не файл в Git.

---

### 4. Helm chart и values

**Коротко.** Helm chart — это пакет манифестов Kubernetes с шаблонами и
значениями по умолчанию: `Chart.yaml`, `values.yaml`, каталог
`templates/`. Values — параметры, которыми один chart настраивают под
разные окружения, не копируя YAML.

**Как работает.**
- `helm install`/`upgrade` рендерит Go-шаблоны из `templates/`, подставляя
  values, и отправляет результат в API. Релиз (release) хранится в
  Secret в namespace, вместе с историей ревизий.
- Приоритет значений: `values.yaml` чарта → `-f my-values.yaml` →
  `--set key=value`. Окружения отличаются файлами values, а не копией
  чарта.
- `helm rollback` возвращает предыдущую ревизию манифестов;
  `helm template` рендерит локально без установки — удобно для ревью и
  CI.

**Что делать / команда.**

```bash
helm template ./chart -f values-prod.yaml | less   # что уедет в кластер
helm upgrade --install app ./chart -n prod -f values-prod.yaml
helm history app -n prod
helm rollback app 3 -n prod
```

**Порядок проверки.** `helm template` → diff с текущим состоянием
(`helm get manifest`) → `helm history` при откате.

**Граница.** Helm — шаблонизатор и менеджер релизов, а не GitOps и не
контроллер состояния: ручные правки в кластере он не откатывает.
`--set` в CI плохо воспроизводим — лучше файл values в Git. Откат
манифестов не откатывает миграции БД.

---

### 5. Pod в состоянии `CrashLoopBackOff`: шаги

**Коротко.** Контейнер стартует и сразу падает, kubelet перезапускает
его с растущей паузой. Смотреть надо три вещи: код выхода, логи
предыдущего запуска и события пода — они называют причину.

**Как работает.**
- `CrashLoopBackOff` — не причина, а режим ретраев: задержка растёт
  от 10 секунд до 5 минут, пока контейнер не стабилизируется.
- Причина видна в `Last State`: `Exit Code`, `Reason`
  (`Error`, `OOMKilled`, `Completed`), и в логах уже упавшего
  экземпляра.
- Типичные причины: ошибка в команде/аргументах, нет файла конфига или
  переменной, неверный DSN к БД, падение миграции, провал liveness,
  нехватка памяти.

**Что делать / команда.**

```bash
kubectl get pod <pod>                       # RESTARTS, STATUS
kubectl describe pod <pod>                  # Last State, Exit Code, Events
kubectl logs <pod> --previous               # логи упавшего контейнера
kubectl logs <pod> -c <container> --tail=100
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState}'
```

**Порядок проверки.** `get` (сколько рестартов) → `describe` (код
выхода и события) → `logs --previous` (что сказало приложение) →
проверить `command/args`, env, ConfigMap/Secret, probe и `resources`.

**Граница.** `logs` без `--previous` покажет пустой или уже новый запуск.
Код 0 при CrashLoop означает, что процесс штатно завершился, а от него
ждут работы — виновата команда запуска, а не приложение.

---

### 6. Pod в состоянии `Pending`: что смотреть первым

**Коротко.** `Pending` значит, что под ещё не запущен: чаще всего
scheduler не может найти узел под его запросы. Первым делом —
`kubectl describe pod` и событие `FailedScheduling`, там прямо написана
причина.

**Как работает.**
- Scheduler фильтрует узлы по `requests` (CPU/память), nodeSelector,
  affinity, taints/tolerations, `maxPods`, затем выбирает лучший.
- Если подходит ноль узлов — под висит в Pending с событием
  `0/N nodes are available: insufficient cpu ...`.
- Вторая частая причина — незабинденный PVC: под ждёт том и не идёт
  дальше планирования.
- Третья — образ ещё не скачан, но это уже `ContainerCreating`/
  `ImagePullBackOff`, а не Pending.

**Что делать / команда.**

```bash
kubectl describe pod <pod> | sed -n '/Events/,$p'
kubectl get nodes
kubectl describe node <node> | grep -A8 'Allocated resources'
kubectl get pvc -n <ns>
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -20
```

**Порядок проверки.** `describe pod` → текст `FailedScheduling` →
сверить `requests` с allocatable на узлах → проверить taints и PVC.

**Граница.** Pending ничего не говорит о приложении: контейнер ещё не
стартовал, логов нет. Увеличение `requests` «на всякий случай» —
типичная причина, что под перестал планироваться.

---

### 7. После релиза выросли ошибки, база перегружена: три проверки

**Коротко.** Первое — что именно изменилось релизом (образ, конфиг,
миграция). Второе — что происходит с базой: соединения, медленные
запросы, блокировки. Третье — как приложение ведёт себя с базой: пул
соединений, ретраи, N+1.

**Как работает.**
- Новая версия часто меняет профиль запросов: добавляет запрос в цикл,
  снимает кэш, открывает соединение на запрос. База упирается в пул или
  в IO.
- «Перегружена» — это не метрика. Смотреть надо: число соединений
  относительно `max_connections`, `pg_stat_activity` по состояниям,
  ожидания и блокировки, slow query, CPU/IO диска.
- Увеличение реплик приложения без учёта пула на реплику даёт
  «connection storm».

**Что делать / команда.**

```bash
kubectl rollout history deploy/<app>
kubectl diff -f deploy.yaml || true
kubectl logs deploy/<app> --since=30m | grep -iE 'error|timeout' | tail
# PostgreSQL
psql -c "select state, count(*) from pg_stat_activity group by 1 order by 2 desc;"
psql -c "select pid, now()-query_start as dur, left(query,80) from pg_stat_activity where state='active' order by dur desc limit 10;"
psql -c "select * from pg_locks where not granted limit 20;"
```

**Порядок проверки.** Diff релиза → метрики соединений и медленных
запросов → логи приложения на таймауты и ретраи. Если виноват релиз —
`kubectl rollout undo deploy/<app>`, но миграцию это не откатит.

**Граница.** Три проверки — это гипотезы, а не доказательство. Откат
приложения при уже применённой миграции может усугубить: схема и старый
код должны быть совместимы.

---

### 8. Почему репликация не заменяет бэкап

**Коротко.** Репликация копирует все изменения, включая ошибочные:
`DROP TABLE`, порчу данных и шифровальщик мгновенно окажутся на реплике.
Бэкап — это независимая точка восстановления на прошлый момент времени,
и проверяют в нём прежде всего возможность восстановления.

**Как работает.**
- Реплика — живая копия для отказоустойчивости и чтения, а не архив.
  Удаление или логическая ошибка повторяется на ней за секунды.
- Бэкап хранится отдельно (другой диск, аккаунт, регион), с retention
  и защитой от изменения (immutable/object lock).
- Для восстановления «на момент до ошибки» нужны WAL-архивы и
  point-in-time recovery, а не только ночной дамп.
- Реплика не спасает от потери всего кластера/аккаунта и от порчи
  данных, если порча доехала до неё.

**Что делать / команда.**

```bash
pg_dump -Fc -d app -f /backup/app.dump          # логический бэкап
pg_restore -l /backup/app.dump | head           # что внутри
pg_basebackup -D /backup/base -Ft -z -P         # физический бэкап
# проверка: восстановить в отдельную БД/кластер и прогнать запросы
```

**Порядок проверки.** Есть ли бэкап за последние сутки → проходит ли
`pg_restore` в тестовое окружение → совпадают ли контрольные суммы/
количество строк → сколько занимает восстановление (RTO) и какой
RPO.

**Граница.** «Бэкап есть» без регулярного теста восстановления ничего
не доказывает: битый дамп обнаруживается только на ресторe. Бэкап на
том же диске, что и БД, — не бэкап.

---

## Источники

- Kubernetes, документация: https://kubernetes.io/docs/home/
- Pod lifecycle и состояния: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- Liveness, readiness и startup probes: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- Deployment: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Service: https://kubernetes.io/docs/concepts/services-networking/service/
- ConfigMap: https://kubernetes.io/docs/concepts/configuration/configmap/
- Secret: https://kubernetes.io/docs/concepts/configuration/secret/
- Управление ресурсами и requests/limits: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- Планирование подов (scheduler): https://kubernetes.io/docs/concepts/scheduling-eviction/
- Helm, документация: https://helm.sh/docs/
- PostgreSQL, резервное копирование и восстановление: https://www.postgresql.org/docs/current/backup.html
- PostgreSQL, continuous archiving и PITR: https://www.postgresql.org/docs/current/continuous-archiving.html
