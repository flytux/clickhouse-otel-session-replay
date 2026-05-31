# ClickHouse + HyperDX + Dice UI

이 디렉터리는 `monitoring` 네임스페이스에 다음 구성을 한 번에 올립니다.

- ClickHouse cluster (`25.12`)
- ClickHouse Keeper
- OTel Collector
- HyperDX + MongoDB
- dice backend + `dice-ui` demo frontend

`dice-ui`는 **브라우저 세션 리플레이 예제 화면**입니다. 이 문서에는 초기 설치, 초기 데이터 적재, 재설치, 그리고 다른 프론트 화면에 세션 리플레이를 붙이는 방법을 정리했습니다.

## 1. 사전 조건

- Kubernetes cluster 접근 가능
- `kubectl`
- `kustomize` with `--enable-helm`
- Ingress class `traefik`
- ClickHouse Operator가 클러스터에 먼저 설치되어 있어야 함
- 로컬 테스트 시 hosts 등록

예시:

```bash
echo "127.0.0.1 hyperdx.local dice-ui.local" | sudo tee -a /etc/hosts
```

## 1.1 현재 설치에 필요한 컨테이너 이미지

아래 목록은 **현재 이 디렉터리의 매니페스트와 실제 실행 중인 구성 기준**입니다.

### 핵심 설치 이미지

| 용도 | 이미지 |
|---|---|
| ClickHouse server | `clickhouse/clickhouse-server:25.12` |
| ClickHouse Keeper | `clickhouse/clickhouse-keeper:25.12` |
| OTel Collector | `otel/opentelemetry-collector-contrib:latest` |
| HyperDX app | `docker.hyperdx.io/hyperdx/hyperdx:2` |
| HyperDX MongoDB | `mongo:5.0.32-focal` |
| dice backend | `flytux/dice:otel` |
| dice-ui frontend | `nginx:1.27-alpine` |

### 설치/초기화/보조 이미지

| 용도 | 이미지 |
|---|---|
| HyperDX initContainer 대기용 | `busybox:1.36` |
| dice 호출/확인용 Job | `curlimages/curl:latest` |
| ClickHouse schema init Job | `clickhouse/clickhouse-server:25.12` |
| backup/restore verify Job | `clickhouse/clickhouse-server:25.12` |
| MinIO | `minio/minio:latest` |
| MinIO init | `minio/mc:latest` |
| Grafana | `grafana/grafana:latest` |

### 외부 선행 설치 항목

이 저장소의 `kustomize build --enable-helm . | kubectl apply -f -`만으로는 ClickHouse Operator 자체를 설치하지 않습니다.  
현재 클러스터에서 확인된 operator 이미지는 아래입니다.

| 용도 | 이미지 |
|---|---|
| ClickHouse Operator | `ghcr.io/clickhouse/clickhouse-operator:latest` |

즉, **새 클러스터에서는 ClickHouse Operator를 먼저 설치한 다음** 이 디렉터리를 적용해야 합니다.

## 2. 처음 설치

배포 루트는 이 디렉터리입니다.

```bash
cd /home/jaehoon/works/clickhouse/clickhouse
kubectl create namespace monitoring
kustomize build --enable-helm . | kubectl apply -f -
```

주요 리소스가 올라올 때까지 대기합니다.

```bash
kubectl -n monitoring wait --for=condition=Available --timeout=600s deploy/hyperdx-mongo
kubectl -n monitoring wait --for=condition=Available --timeout=600s deploy/hyperdx
kubectl -n monitoring wait --for=condition=Available --timeout=600s deploy/otel-collector
kubectl -n monitoring wait --for=condition=complete --timeout=600s job/clickhouse-init
kubectl -n monitoring get pods -o wide
kubectl -n monitoring get pvc
```

## 3. 설치 직후 실제로 무엇이 자동 설정되는지

### ClickHouse

`manifests/init-jobs.yaml`의 `clickhouse-init` Job이 다음 테이블을 생성합니다.

- `otel.otel_logs`
- `otel.otel_traces`
- `otel.otel_metrics_*`
- `otel.otel_sessions`
- `otel.hyperdx_sessions`

`hyperdx_sessions`는 브라우저 rrweb 이벤트 저장용 테이블입니다.

### OTel Collector

`manifests/configmaps.yaml`에서:

- 일반 로그는 `otel_logs`
- rrweb 세션 리플레이 로그는 `hyperdx_sessions`
- traces는 `otel_traces`

로 들어가도록 라우팅합니다.

### HyperDX

`manifests/hyperdx.yaml`의 `DEFAULT_SOURCES`가 fresh Mongo 초기화 시 다음 source를 만듭니다.

- Logs
- Traces
- Metrics
- Sessions

특히 `Sessions` source는 아래처럼 시드됩니다.

- `kind: session`
- `disabled: false`
- `from.tableName: hyperdx_sessions`

## 4. 초기 상태 확인

Mongo에는 **설정/메타데이터**, ClickHouse에는 **원본 관측 데이터**가 저장됩니다.

```bash
kubectl -n monitoring exec deploy/hyperdx-mongo -- \
  mongosh --quiet mongodb://localhost:27017/hyperdx --eval '
printjson({
  teams: db.teams.countDocuments(),
  users: db.users.countDocuments(),
  sources: db.sources.countDocuments(),
  connections: db.connections.countDocuments()
});
printjson(db.sources.findOne(
  { name: "Sessions" },
  { _id: 0, name: 1, kind: 1, disabled: 1, connection: 1, from: 1 }
));
'
```

HyperDX team API key는 Mongo fresh install 때 새로 생성됩니다.

```bash
kubectl -n monitoring exec deploy/hyperdx-mongo -- \
  mongosh --quiet mongodb://localhost:27017/hyperdx --eval '
printjson(db.teams.findOne({}, { _id: 0, name: 1, apiKey: 1 }));
'
```

## 5. dice-ui에 HyperDX API key 주입

`dice-ui`는 ConfigMap의 `hyperdxApiKey`가 비어 있으면 화면은 열리지만 세션 리플레이는 저장하지 않습니다.

먼저 현재 API key를 확인합니다.

```bash
HDX_API_KEY=$(kubectl -n monitoring exec deploy/hyperdx-mongo -- \
  mongosh --quiet mongodb://localhost:27017/hyperdx --eval '
const team = db.teams.findOne({}, { apiKey: 1 });
print(team?.apiKey ?? "");
' | tail -n 1)

echo "$HDX_API_KEY"
```

그 다음 `manifests/dice-ui.yaml`의 `app-config.js`에서 값을 넣습니다.

```js
window.APP_CONFIG = Object.freeze({
  hyperdxApiKey: '여기에_위에서_확인한_API_KEY',
  hyperdxUrl: `${window.location.origin}/hdx`,
  serviceName: 'dice-ui',
});
```

적용:

```bash
kubectl -n monitoring apply -f manifests/dice-ui.yaml
kubectl -n monitoring rollout restart deploy/dice-ui
kubectl -n monitoring rollout status deploy/dice-ui --timeout=240s
```

## 6. 초기 데이터 적재 방법

이 구성은 seed data를 DB에 미리 넣지 않습니다. 대신 `dice-ui`를 열고 실제 브라우저 동작을 만들면 데이터가 적재됩니다.

1. `http://dice-ui.local` 접속
2. 상단의 큰 Session ID가 보이는지 확인
3. `RollDice` 버튼을 여러 번 클릭
4. 페이지 이동/새로고침/대기 등 브라우저 이벤트 생성

그러면 아래 데이터가 쌓입니다.

- 브라우저 trace: `otel.otel_traces`
- 일반 브라우저/앱 로그: `otel.otel_logs`
- rrweb replay 이벤트: `otel.hyperdx_sessions`

확인:

```bash
kubectl -n monitoring exec otel-clickhouse-0-0-0 -- \
  clickhouse-client --query "
SELECT 'otel_traces' AS table, count() AS rows FROM otel.otel_traces
UNION ALL
SELECT 'otel_logs', count() FROM otel.otel_logs
UNION ALL
SELECT 'hyperdx_sessions', count() FROM otel.hyperdx_sessions
FORMAT Vertical"
```

샘플 세션 데이터:

```bash
kubectl -n monitoring exec otel-clickhouse-0-0-0 -- \
  clickhouse-client --query "
SELECT TimestampTime, ServiceName, TraceId, SpanId, left(toString(Body), 120) AS Body
FROM otel.hyperdx_sessions
ORDER BY TimestampTime DESC
LIMIT 5
FORMAT Vertical"
```

## 7. HyperDX 화면 확인

- HyperDX: `http://hyperdx.local`
- Sessions: `http://hyperdx.local/sessions`
- Demo UI: `http://dice-ui.local`

`/sessions`가 비어 있으면 보통 아래 순서로 확인합니다.

1. `db.sources`의 `Sessions.disabled` 값
2. `db.teams`에 API key가 새로 생성되었는지
3. `dice-ui`의 `hyperdxApiKey`가 최신 값인지
4. `otel.hyperdx_sessions`에 rrweb row가 들어왔는지
5. `otel.otel_traces`에 `rum.sessionId`가 보이는지

## 8. 전체 삭제 후 완전 재설치

Mongo, ClickHouse, HyperDX까지 전부 fresh 상태로 재현하려면 namespace 자체를 삭제하는 편이 가장 명확합니다.

```bash
kubectl delete namespace monitoring
kubectl create namespace monitoring
cd /home/jaehoon/works/clickhouse/clickhouse
kustomize build --enable-helm . | kubectl apply -f -
```

주의:

- `monitoring` namespace를 지우면 PVC도 함께 지워질 수 있습니다.
- Mongo fresh install이면 HyperDX team API key는 **새로 생성**됩니다.
- 따라서 재설치 후에는 `dice-ui`나 다른 frontend의 `hyperdxApiKey`를 다시 맞춰야 합니다.

## 9. 다른 frontend 화면에 세션 리플레이 붙이기

`dice-ui`는 가장 단순한 기준 구현입니다. 다른 화면에도 아래 4가지만 맞추면 동일하게 붙일 수 있습니다.

### 9.1 필수 조건

1. 브라우저에서 `@hyperdx/browser` 초기화
2. 세션 이벤트를 same-origin `/hdx/v1/*`로 전송
3. 서버/프록시에서 `/hdx/v1/`를 OTel Collector `4318`로 프록시
4. 최신 HyperDX team API key 사용

### 9.2 최소 설정 코드

아래 코드는 다른 화면으로 옮길 때의 최소 예시입니다.

```html
<script>
  window.APP_CONFIG = {
    hyperdxApiKey: 'YOUR_TEAM_API_KEY',
    hyperdxUrl: `${window.location.origin}/hdx`,
    serviceName: 'my-frontend',
  };
</script>

<script type="module">
  const module = await import('https://cdn.jsdelivr.net/npm/@hyperdx/browser@0.24.0/+esm');
  const HyperDX = module.default;

  HyperDX.init({
    apiKey: window.APP_CONFIG.hyperdxApiKey,
    service: window.APP_CONFIG.serviceName,
    url: window.APP_CONFIG.hyperdxUrl,
    consoleCapture: true,
    advancedNetworkCapture: true,
    tracePropagationTargets: [/\/api\//],
    maskAllInputs: false,
    otelResourceAttributes: {
      'deployment.environment': 'demo',
      'service.version': '1.0.0',
    },
  });

  HyperDX.setGlobalAttributes({
    userId: '8d5f3f7a-2e10-4d5d-98a6-7ab3ad6f1c29',
    userName: 'lucky-otter-8d5f3f7a',
    userEmail: 'lucky-otter-8d5f3f7a@demo.local',
    teamName: 'team-alpha',
    browserLanguage: navigator.language ?? '-',
    browserPlatform: navigator.userAgentData?.platform ?? navigator.platform ?? '-',
  });

  console.log('sessionId', HyperDX.getSessionId?.());

  document.getElementById('action-button')?.addEventListener('click', () => {
    HyperDX.addAction('action-button-clicked', {
      page: window.location.pathname,
    });
  });

  window.addEventListener('error', (event) => {
    HyperDX.recordException(event.error ?? new Error(String(event.message)), {
      component: 'my-frontend',
    });
  });
</script>
```

### 9.3 프록시 설정

브라우저가 직접 HyperDX app으로 보내는 것이 아니라, 현재 구성에서는 OTel Collector OTLP HTTP receiver로 보내야 합니다.

`dice-ui`와 같은 nginx 기준:

```nginx
location /hdx/v1/ {
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_pass http://otel-collector:4318/v1/;
}
```

이 설정이 빠지면 브라우저에서 `/hdx/v1/traces` 또는 `/hdx/v1/logs`에 404가 날 수 있습니다.

### 9.4 화면에 바로 보이게 하면 좋은 정보

`dice-ui`처럼 아래를 같이 보여주면 운영/디버깅이 쉬워집니다.

- 현재 Session ID
- HyperDX enabled 여부
- ingest URL
- 사용자 브라우저 정보
- 버튼 클릭/화면 이동 로그

예시:

```js
function renderSessionInfo(HyperDX) {
  return {
    sessionId: HyperDX.getSessionId?.() ?? '-',
    ingestUrl: window.APP_CONFIG.hyperdxUrl,
    replay: 'enabled',
  };
}
```

### 9.5 세션 ID 기반 UI 연출

`dice-ui`는 세션 ID를 해시해서 파스텔 배경을 만듭니다. 다른 화면에서도 같은 방식으로 세션 단위 시각 구분이 가능합니다.

```js
function hashString(value) {
  let hash = 0;
  for (let i = 0; i < value.length; i += 1) {
    hash = (hash * 31 + value.charCodeAt(i)) % 2147483647;
  }
  return hash;
}

function buildPastelPalette(sessionId) {
  const seed = hashString(sessionId);
  const hue = seed % 360;
  const accentHue = (hue + 32) % 360;
  return {
    start: `hsl(${hue} 70% 84%)`,
    end: `hsl(${accentHue} 66% 76%)`,
  };
}
```

### 9.6 다른 화면 적용 체크리스트

1. API key가 최신 HyperDX team key인지 확인
2. `/hdx/v1/` 프록시가 OTel Collector로 연결되는지 확인
3. `serviceName`을 화면/앱 단위로 분리
4. 주요 버튼 클릭에 `addAction()` 추가
5. 에러는 `recordException()`으로 보내기
6. Session ID를 화면에 표시해서 현재 연결 상태를 눈으로 확인
7. HyperDX Sessions 화면에서 replay가 실제 보이는지 확인

## 10. 참고 파일

- `kustomization.yaml`: Helm-enabled 설치 진입점
- `values.yaml`: ClickHouse image/version 및 cluster spec
- `manifests/configmaps.yaml`: OTel Collector routing
- `manifests/init-jobs.yaml`: ClickHouse schema bootstrap
- `manifests/hyperdx.yaml`: HyperDX + Mongo + source seed
- `manifests/dice-ui.yaml`: 세션 리플레이 예제 frontend
