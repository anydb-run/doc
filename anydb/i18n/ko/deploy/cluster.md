# 프로덕션 클러스터

단일 노드에서 프로덕션 클러스터로 확장하는 과정은 이미지 교체나 외부 코디네이션 컴포넌트 도입 없이 가능합니다.

각 호스트에 [NestedText](https://nestedtext.org/) 구성 디렉터리 하나만 `/etc/anydb`에 배치하면 3노드 대칭 HA 클러스터를 배포하거나, 역할별로 저장-계산 분리 아키텍처로 확장할 수 있습니다.

프로덕션 환경에서는 두 가지 설치 방법을 모두 지원합니다. GitHub Releases에서 Linux 바이너리 패키지를 다운로드하여 systemd에 위임하거나, 공식 Docker 이미지를 직접 사용하여 컨테이너로 실행할 수 있습니다.

## 바이너리 설치 (프로덕션 베어메탈 권장)

다음 예제는 GitHub Releases에서 해당 아키텍처의 압축 파일을 다운로드하고 SHA-256 다이제스트를 검증합니다. `VERSION`은 대상 릴리스 버전(예: `v0.1.0`)으로, `ARCH`는 `x86_64` 또는 `aarch64`로 대체하세요:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

압축 파일은 `anydb/` 하위 디렉터리로 일괄 추출하여 현재 작업 디렉터리가 오염되지 않도록 하며, 내부 구조는 다음과 같습니다:

- `anydb/anydbd`: 서버 사이드 메인 프로세스
- `anydb/anydb`: CLI 클라이언트 및 운영 도구
- `anydb/conf/`: 기본 단일 노드 구성 디렉터리(`node.nt`, `obj.nt`, `pg.nt`, `s3.nt` 포함)
- `anydb/anydb.service`: systemd 서비스 유닛 템플릿
- `anydb/LICENSE`: 오픈소스 라이선스

바이너리, 구성 디렉터리, systemd 서비스 유닛을 시스템 경로에 설치하고 데이터 디렉터리를 생성합니다:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

프로덕션 환경에서는 `/etc/default/anydb` 또는 systemd 오버라이드 파일(`sudo systemctl edit anydb`)을 통해 `ANYDB_POSTGRESQL_PASSWORD`를 설정하고, 비밀번호를 유닛 파일에 하드코딩하지 마세요. 루트 테넌트 `adb1` 관리 토큰은 첫 배포 후 `anydb init`를 통해 발급받으세요.

각 구성 파일 필드의 의미와 기본값은 [구성 파일 참조](./config.md)를 확인하세요.

## 포트 및 네트워크 계획

대외 포트(`5432`, `9000`, `9187`) 외에, 노드 간 QUIC 통신은 `peer_listen`부터 시작하는 연속 3개 UDP 포트(기본값 `9200`~`9202`)를 사용합니다.

배포 전에 클러스터 내부 방화벽에서 해당 UDP 포트 구간의 트래픽을 허용하세요.

`admin_listen`은 헬스 체크, 모니터링 지표, 관리 인터페이스를 제공합니다. 프로덕션 환경에서는 내부 네트워크 또는 로컬 주체에 바인딩하여 공용 인터넷에 직접 노출되지 않도록 하세요.

## 시나리오 1: 3노드 대칭 HA 클러스터

내부 네트워크 3대 호스트가 각각 `10.0.0.1`(노드 1), `10.0.0.2`(노드 2), `10.0.0.3`(노드 3)이라고 가정하고, 이들은 3-레プリ카 위증 컨센서스와 `2+1` 오차 정정 코딩 객체 풀을 함께 구성하여 단일 노드 장애 시에도 데이터 손실 없이 서비스를 중단하지 않습니다.

노드 1에서 구성 디렉터리 `./conf`를 생성하고 다음 4개 파일을 작성합니다:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

노드 2와 노드 3에는 동일한 디렉터리를 사용하되, `node.nt`의 `node_id`, `admin_listen`, `peer_listen`을 각각 노드 2(`2`, `10.0.0.2:9187`, `10.0.0.2:9200`)와 노드 3(`3`, `10.0.0.3:9187`, `10.0.0.3:9200`)으로 변경합니다.

3대 호스트는 다음 중 하나의 방식으로 서비스를 시작합니다.

방법 A: 베어메탈 systemd 시작

구성을 `/etc/anydb`에 복사하고 `/etc/default/anydb`에 데이터베이스 비밀번호를 기록한 후 시작합니다:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

포그라운드에서 시작 명령을 직접 검증할 수도 있습니다:

```sh
anydbd --conf-dir /etc/anydb
```

방법 B: Docker 컨테이너 시작

3대 호스트에서 각각 로컬 구성 및 데이터 디렉터리를 마운트하고, 호스트 네트워크 모드로 컨테이너를 시작합니다:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

3개 노드 모두 시작된 후, 노드 준비 상태와 위증 컨센서스 상태를 확인합니다:

먼저 노드 응답의 일회용 루트 테넌트 `adb1` 토큰으로 관리 자격 증명을 확보한 뒤, 다음 관리 인터페이스 쿼리를 실행합니다.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

이 상태에서 임의 노드의 `5432` 또는 `9000` 포트에 데이터를 쓰면, 샤딩 라우팅과 객체 레이어를 통해 노드 간 영속화가 자동으로 완료됩니다. 비즈니스 측에서는 프론트 엔드에 일반적인 4층 로드 밸런서를 연결하면 외부에 통합 진입점을 제공할 수 있습니다.

## 시나리오 2: 역할별 저장-계산 분리 클러스터

비즈니스 처리량이 계속 증가하면, 상태가 있는 저장과 상태가 없는 계산 엔트포인트를 분리하여 배포하고 각 레이어를 독립적으로 확장·축소할 수 있습니다.

- 독립 무상태 프로토콜 게이트웨이(예: 노드 4 `10.0.0.4`):

  `node.nt`에서 로컬 저장과 컨센서스를 비활성화하고, 백엔드 클러스터로 향하는 라우팅 목록만 유지하며, 구성 디렉터리에는 `pg.nt` 또는 `s3.nt`만 배치합니다.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- 독립 비동기 컴팩션 노드:

  저비용 머신에 `compact.nt`를 구성하고 `anydbd --roles compact` 또는 독립 데몬 `anydb-compactd`를 실행합니다.

  LSM 머지 및 가비지 컬렉션을 온라인 쿼리 노드에서 분리합니다.

- 교차 IDC 양방향 TLS 강화:

  노드가 공용 인터넷을 통해 통신하는 경우, `node.nt`의 `tls` 섹션에 `peer_ca_cert`, `peer_cert`, `peer_key`를 모두 구성하여 노드 간 QUIC 양방향 인증 및 암호화를 활성화해야 합니다.

- Linux 베어 NVMe 직적:

  프로덕션 저장 노드에서 `obj.nt`의 `nvme_li`에 베어 블록 디바이스 경로를 선언할 수 있습니다.

  최초 빈 베어 디스크 초기화는 `--roles obj --init-raw-cluster <32자 16진수 클러스터 식별자> --init-raw-device <메이저:마이너:바이트수>`를 통해 디바이스 신원을 명시적으로 승인해야 하며, 시스템 디스크에 오기입하는 것을 방지합니다.

## 다음 단계

- [초기화 및 자격 증명 관리](./init.md): 클러스터 노드에서 `admin_uds`와 `anydb init`를 통해 전체 엔진 통합 초기화를 수행합니다.
- [PostgreSQL 프로비저닝 및 권한](../pg/provision.md): 데이터베이스 연결, 다중 조직 리소스 관리, 내장 확장 사용 및 사용량 쿼리.
- [오브젝트 스토리지 프로비저닝 및 배포](../storage/provision.md): 액세스 키 발급 후 AWS CLI 또는 SDK로 객체 읽기/쓰기.
- [오브젝트 스토리지 온라인 확장 및 운영](../storage/ops.md): 사전 검사, 핫 확장, 웨이트 트래픽 분산 및 그레이 드레인.
- [함수 런타임 프로비저닝 및 배포](../fn/provision.md): 함수 배포, 키 관리 및 트리거 설정.
- [구성 파일 참조](./config.md): 모든 `.nt` 구성 파일 및 환경 변수의 완전한 설명을 확인합니다.
- [아키텍처 개요](../arch/overview.md): 계층별 설계, 멀티 테넌트 거버넌스 및 각 계층 통합 방식 파악(자세한 내용은 [오브젝트 스토리지 계층](../arch/storage.md) 및 [관계형 데이터베이스 계층](../arch/db.md) 참조).
