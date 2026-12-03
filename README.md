> **한국어 번역본** (원본 문서: [README.zh.md](README.zh.md))

# IVI Whitelist Manager · 네트워크 허용 목록 관리

차량용 Android에서 앱 네트워크 허용 목록을 관리하고, IVI Linux 백엔드와 연동하여 B2C / B2B 구성을 저장 및 적용합니다.

Manage application network allowlists on an Android head unit, with an IVI Linux backend that saves and applies B2C / B2B settings.

[한국어](#한국어) · [English](#english) · [동작 원리](#동작-원리) · [Architecture](#architecture)

## 화면 예시 / App preview

![네트워크 허용 목록 관리 헤드유닛 화면 예시 / IVI Whitelist Manager on a head unit](docs/images/app-example.jpg)

## 한국어

### 기능

- 현재 Android 사용자에게 설치된 앱의 이름, 아이콘 및 패키지명을 읽습니다.
- 앱 이름 또는 패키지명으로 검색하고, 전체 앱·추가된 앱·저장 대기 항목을 필터링하며, 시스템 앱 표시 여부를 전환합니다.
- 추가 목록의 앱에 대해 B2C 또는 B2B를 선택하고 일괄 "저장 및 적용(保存并应用)"을 수행합니다.
- 화면에서 실수로 삭제되지 않도록 시스템 기본 목록과 관리 앱 자체를 보존합니다.
- 연결 상태, 저장된 리비전, IVI 적용 리비전 및 Android 목록 조회 카운터를 확인합니다.
- 일반 새로고침은 저장되지 않은 선택을 유지하며, 동시 수정 충돌 시 다시 불러오기(重载)를 안내합니다. "새로고침(刷新)"을 길게 누르면 재적용을 요청할 수 있습니다.
- 관리 앱 자체를 통해 HTTP / HTTPS 웹사이트 연결성을 테스트하며 사용자 지정 테스트 URL을 지원합니다.

### 동작 원리

아래 다이어그램은 Android APK **1.1.0** 및 IVI 백엔드 **2026-11-12-v7-android-control**에 해당합니다. 화살표는 요청, 응답 또는 논리적 호출을 나타내며 반드시 독립된 TCP 연결을 의미하지는 않습니다. 다이어그램은 통신 및 소프트웨어 흐름을 설명하며, 실제 런타임 상태는 `status`와 Android 측 검증으로 확인해야 합니다.

다이어그램의 `::99`, `::108`은 각각 Android 주소 `fd53:7cb8:383:3::99`와 IVI 주소 `fd53:7cb8:383:3::108`의 약칭이며, `::1`은 IVI의 IPv6 루프백 주소입니다. 게이트웨이 UID `944`는 페어링된 펌웨어에서 관찰된 값이며, 프로그램은 실행 시 서비스/프로세스 정보를 통해 확인합니다.

#### 1. 전체 구조

```mermaid
flowchart TB
    subgraph EDIT["목록 편집 및 영구 저장"]
        APK["Android 관리 APK<br/>설치된 앱 조회 및 패키지/APN 선택"]
        NAT["IVI 정밀 포워딩<br/>Android 출발지 포트 24000–24007<br/>대상 50007 → 23003"]
        API["IVI 일반 HTTP API<br/>GET state / PUT packages / POST apply"]
        SETTINGS["영구 저장 settings.json<br/>/lge/app_rw/ivi-package-overlay-managed/data"]
        MANAGER["백그라운드 관리자<br/>설정 리비전 및 적용 요청 감지"]
        APK --> NAT --> API --> SETTINGS --> MANAGER
    end
    subgraph SYNC["시스템 목록 읽기"]
        RPS["Android RsiProxyService<br/>system UID 1000"]
        GW["기존 rsi-gateway<br/>Android 진입점 50005"]
        OVERLAY["목록 응답 병합 계층<br/>수신 대기 ::1:23002"]
        ACCOUNT["기존 account<br/>백엔드 ::108:30002<br/>appPackages 원본 리소스"]
        RPS -->|먼저 개수 조회 후 전체 목록 조회| GW
        GW -->|UID 944가 ::108:30002로<br/>::1:23002에 정밀 DNAT| OVERLAY
        OVERLAY -->|원본 리소스 읽기| ACCOUNT
        ACCOUNT -->|원본 목록| OVERLAY
        OVERLAY -->|원본 목록 + 누락된 추가 항목<br/>개수와 전체 응답 일치| GW
        GW -->|RSI 반환| RPS
        MANAGER -->|새 세대 빌드 및 활성화| OVERLAY
    end
    subgraph APPLY["Android 시스템 반영"]
        PM["PackageManager<br/>패키지명 → 현재 UID"]
        NETD["NetworkManagementService → netd<br/>해당 UID의 IVI 50005–50007 IPv6 허용"]
        AMS["WHITE_LIST_CHANGED → AMS → ActivityThread<br/>프로세스별 B2B / B2C 속성"]
        APP["대상 앱의 네트워크 스택"]
        PROXY["현재 IVI 비즈니스 프록시<br/>B2B 50006 / B2C 50007"]
        WEB["대상 웹사이트 / 비즈니스 서버"]
        RPS --> PM
        PM --> NETD
        PM --> AMS
        NETD --> APP
        AMS --> APP
        APP --> PROXY --> WEB
    end
```

관리 APK는 일반 앱 UID로 실행되어 설치된 앱 정보를 읽고 추가 목록을 편집합니다. 펌웨어 기존 `RsiProxyService`가 목록을 소비하여 패키지명에 해당하는 UID를 해석하고 시스템 네트워크 허용 및 앱 프로세스의 B2B / B2C 속성을 설정합니다.

#### 2. 목록 저장 및 리비전 검증

```mermaid
sequenceDiagram
    participant UI as Android 관리 APK
    participant NAT as IVI 정밀 포워딩 규칙
    participant API as IVI HTTP API :23003
    participant CFG as data/settings.json
    participant M as 백그라운드 관리자
    UI->>NAT: TCP 출발지 포트 24000–24007 → IVI :50007
    NAT->>API: ::108:23003으로 DNAT
    UI->>API: GET /api/v1/state
    API-->>UI: 현재 목록, desiredRevision, 적용 상태
    UI->>API: PUT /api/v1/packages (expectedRevision + packages)
    API->>API: 실제 출발지 주소/포트, 패키지명, APN, 리비전 번호 검증
    alt 리비전 충돌
        API-->>UI: HTTP 409, 다시 불러오기 필요
    else 리비전 일치 및 목록 변경됨
        API->>CFG: 이전 설정 사본 저장, 새 목록 기록
        API->>M: 적용 요청, 관리자 깨우기
        API-->>UI: HTTP 202 + 새 desiredRevision
    end
    UI->>API: GET /api/v1/state (후속 폴링)
    API-->>UI: appliedRevision / 실행 상태 / 목록 조회 카운터
```

관리 인터페이스는 `GET /api/v1/state`, `PUT /api/v1/packages`, `POST /api/v1/apply`만 제공합니다. 저장 시 `expectedRevision`을 포함하며 리비전 충돌 시 HTTP 409를 반환합니다. 저장 성공 후의 기대 리비전과 시스템에 실제로 반영되는 것은 서로 다른 단계입니다. 관리 APK 자신은 B2C 목록에 유지되며, 기존 시스템 목록은 응답 병합 시 보존됩니다.

#### 3. 목록 병합 및 시스템 목록 조회

```mermaid
sequenceDiagram
    participant M as 관리자(root)
    participant A as account :30002
    participant O as 병합 계층 ::1:23002
    participant G as rsi-gateway
    participant R as Android RsiProxyService
    M->>A: 계정 컨텍스트, count, 페이지별 목록 읽기
    M->>A: count 재확인, 전체 읽기 반복, 계정 컨텍스트 재확인
    M->>M: 원본 표 + 설정 추가 항목 → 일관된 스냅샷
    M->>O: 워커 프로세스 시작, READY 검증
    M->>G: 정밀 라우팅 설치 후 새로고침 요청(설정이 허용하면 게이트웨이 재시작)
    R->>G: :50005를 통해 appPackages count 요청
    G->>O: 대상 :30002로의 게이트웨이 연결을 정밀 포워딩
    O-->>R: 병합된 개수 N + K(게이트웨이 경유 반환)
    R->>G: 전체 목록 요청, limit = N + K
    G->>O: 정밀 포워딩
    O-->>R: 동일 스냅샷의 전체 목록(게이트웨이 경유 반환)
```

원본 목록은 account의 `/colorservicemanagement/appPackages/` 리소스에서 가져옵니다. 관리자는 계정 컨텍스트, 페이징 전후 개수 및 두 번의 전체 읽기 콘텐츠 다이제스트를 확인한 뒤 일관된 스냅샷을 구성합니다. 원본 표 N개 항목에 실제 누락된 K개 항목을 더해 병합 총수는 N + K가 되며, 기존 항목은 중복 추가되지 않고 APN 충돌 시 적용을 차단하며 실패 시 설정을 유지하고 주기적으로 재시도합니다.

데이터 포워딩은 IVI IPv6 `nat OUTPUT`에 위치하며 게이트웨이 UID, 대상 `::108`, TCP `30002`에만 일치하여 `[::1]:23002`로 DNAT합니다. 관리자와 병합 워커 프로세스는 자기 자신에게 다시 포워딩되는 것을 피하기 위해 다른 UID로 원본 표를 읽습니다. 병합 계층은 정확히 일치하는 목록 개수 / 전체 요청만 재작성하며, 다른 요청은 통과시키고 기존 `rsi-gateway`와 `account` 바이너리는 그대로 유지됩니다.

#### 4. 영구화 및 부팅 복구

```mermaid
flowchart LR
    HOOK["펌웨어 기존 부팅 체인<br/>/lge/app_rw/ssh/boot-hook.sh --serve<br/>root sshd-persistent.service"]
    BOOT["자체 부팅 블록 백그라운드 호출<br/>ivi-package-overlay boot"]
    UNIT["설치 기록 및 바이너리 검증<br/>/run/systemd/system/<br/>ivi-package-overlay-managed.service 재구성"]
    M["관리자 시작<br/>app_rw 설정 읽기"]
    DATA["데이터 워커 프로세스와 정밀 규칙 재구성"]
    CONTROL["HTTP 제어 인터페이스 및 제어 규칙 시작"]
    HOOK --> BOOT --> UNIT --> M
    M --> DATA
    M --> CONTROL
```

고정 설치 프로그램은 `/lge/app_rw/ivi-package-overlay-managed/ivi-package-overlay-linux-arm64`에 위치합니다. 영구 디렉터리의 `settings.json`은 목록과 기대 설정을, `install.json`은 설치 신원과 검증 정보를, `generations/`는 세대별 스냅샷 및 트랜잭션 기록을 저장하며, `/run/systemd/system/ivi-package-overlay-managed.service`는 매 부팅 시 영구 진입점에 의해 복원되는 임시 유닛입니다.

`autostartConfigured` / `bootEnabled`는 부팅 진입점이 구성되었음을 나타내며, 실제 재부팅 복구는 대상 기기에서 검증해야 합니다.

#### 5. 포트 및 적용 경계

| 포트 / 범위 | 위치 | 용도 |
| --- | --- | --- |
| TCP `50005` | IVI `::108` | 기존 RSI 게이트웨이 진입점, Android 시스템의 목록 및 계정 리소스 조회용 |
| TCP `30002` | IVI `::108` | account 원본 리소스 백엔드, Android가 이 포트로 직접 목록을 가져오지는 않음 |
| TCP `23002` | IVI `::1` | 목록 병합 계층, 게이트웨이가 정밀 포워딩한 백엔드 트래픽 수신 |
| TCP `50006` | IVI `::108` | 현재 B2B 비즈니스 프록시 |
| TCP `50007` | IVI `::108` | 현재 B2C 비즈니스 프록시; 지정된 출발지 및 출발지 포트의 관리 연결은 `23003`으로 전달 |
| TCP `24000–24007` | Android 출발지 포트 | 관리 APK 제어 연결에 사용하는 출발지 포트 풀 |
| TCP `23003` | IVI `::108` | 일반 HTTP 제어 API |

제어 포워딩은 `nat PREROUTING`을 통해 일치하는 출발지의 `50007` 요청을 `23003`으로 전달하고, 짝을 이루는 `filter INPUT` / `filter OUTPUT` 규칙이 요청과 응답을 허용합니다. 설치 및 정리는 정확한 튜플과 자체 기록을 기준으로 처리됩니다.

Android 반영은 두 체인을 포함합니다: `NetworkManagementService → netd`가 해당 UID의 IVI `50005–50007` IPv6 접근을 허용하고, `WHITE_LIST_CHANGED → AMS → ActivityThread`가 프로세스의 B2B / B2C 속성을 갱신하여 커스텀 Java `DefaultProxySelector`가 비즈니스 프록시를 선택할 수 있게 합니다. native 네트워크 스택은 여전히 자체적인 프록시 지원이 필요하며, 대상 사이트 정책·DNS 및 외부 라우팅은 해당 구성 요소가 결정합니다.

저장 성공, 워커 프로세스 `READY`, 게이트웨이의 개수/전체 응답 수신, 대상 앱의 실제 통신은 각각 별개의 단계입니다. 목록 작업과 제어 작업은 독립적으로 실행되므로 목록 조회 실패만으로 제어 작업 중단을 설명할 수 없으며, 추가 목록에서 항목을 제거하더라도 기존 Android UID 허용이 즉시 철회되지는 않습니다.

### 환경 요구 사항

| 환경 | 요구 사항 |
| --- | --- |
| IVI Linux | ARM64 / AArch64; root shell 및 페어링된 펌웨어의 RSI, account, 서비스 및 IPv6 방화벽 규칙 환경 필요 |
| 영구화 및 자동 시작 | `/lge/app_rw` 쓰기 가능, 펌웨어에서 호출하는 기존 `/lge/app_rw/ssh/boot-hook.sh` root 부팅 체인 존재 |
| 차량용 Android | Android 5.0 / API 21 이상; APK의 targetSdk는 28; 일반 앱 UID로 실행되며 Android root 불필요 |
| 내부 네트워크 | Android와 IVI Linux 간 페어링된 내부 IPv6 경로 존재, 기본 IVI 주소는 `fd53:7cb8:383:3::108` |
| 설치 도구 | 기존 SSH / 파일 전송 채널로 백엔드 배포; PC에 Android Platform Tools를 설치해 ADB로 차량 Android에 접근 가능해야 함 |

본 릴리스 패키지는 위 차량용 환경에 적합합니다. 다른 펌웨어는 경로, 서비스 또는 네트워크 레이아웃이 다를 수 있으므로 먼저 호환성을 확인해야 합니다.

### 배포

#### 1. Linux 백엔드 업로드

**IVI Linux root shell**에서 배포 디렉터리를 생성합니다:

```sh
mkdir -p /lge/app_rw/ivi-whitelist-manager-release
```

기존 파일 전송 채널을 통해 `ivi-package-overlay-linux-arm64`와 `rollback.sh`를 해당 디렉터리에 업로드합니다. 롤백 스크립트가 백엔드를 찾을 수 있도록 두 파일을 같은 디렉터리에 두어야 합니다.

#### 2. 백엔드 및 관리 인터페이스 활성화

계속해서 **IVI Linux root shell**에서 실행합니다:

```sh
cd /lge/app_rw/ivi-whitelist-manager-release
chmod 700 ivi-package-overlay-linux-arm64
./ivi-package-overlay-linux-arm64 start --autostart --control
./ivi-package-overlay-linux-arm64 status
```

`start`는 현재 설정을 유지하면서 관리 APK 패키지명 `com.ivi.whitelist.manager`를 미리 추가합니다. `--autostart`는 부팅 시 자동 시작을 구성하고, `--control`은 Android 관리 채널을 활성화합니다.

상태에서 `runtime.state`가 `RUNNING`, `control.state`가 `READY`인지 확인합니다. 이는 Linux 런타임과 제어 인터페이스가 준비되었음을 의미하며, Android 목록 조회 및 실제 통신은 APK 설치 후 계속 확인해야 합니다.

관리 데이터와 설정은 `/lge/app_rw/ivi-package-overlay-managed/data`에 저장됩니다. 백엔드는 `/lge/app_rw/ssh/boot-hook.sh`의 root `--serve` 분기를 통해 자동 시작됩니다.

#### 3. Android 앱 설치

**PC 터미널**에서 APK가 있는 디렉터리로 이동해 ADB가 차량용 Android에 연결되었는지 확인한 뒤 실행합니다:

```sh
adb devices
adb install -r ivi-whitelist-manager-1.1.0.apk
adb shell am start -n com.ivi.whitelist.manager/.MainActivity
```

여러 대의 Android 기기가 동시에 연결된 경우 각 ADB 명령에 `-s SERIAL`을 지정하세요. `install -r`은 설치 또는 덮어쓰기 업그레이드에 사용되며, 기존 앱을 업그레이드할 때는 서명 호환성을 유지해야 합니다.

앱은 기본적으로 `fd53:7cb8:383:3::108`에 연결합니다. 주소가 다를 경우 "연결 및 테스트 설정(连接与测试设置)"을 열어 HTTP URL이 아닌 해당 내부 IPv6 주소를 입력하세요.

최초 설치 후 정상적인 `PACKAGE_ADDED` / RSI 새로고침 체인이 관리 앱의 UID 접근 허용을 처리합니다. 백엔드 목록에 패키지명을 추가하는 것과 Android가 UID 접근 허용을 완료하는 것은 별도의 단계입니다.

#### 4. 배포 결과 확인

1. 앱이 차량 상태와 앱 목록을 읽을 수 있는지 확인합니다.
2. 추가 앱 하나를 체크하고 B2C / B2B를 선택한 뒤 "저장 및 적용(保存并应用)"을 탭합니다.
3. 동기화 세부 정보에서 저장 리비전과 IVI 적용 리전이 일치하는지 확인하고 Android 목록 조회 카운터를 관찰합니다.
4. "네트워크 연결 테스트(联网测试)"로 관리 앱의 이번 요청 결과를 확인한 뒤 대상 앱에서 실제 비즈니스 통신을 검증합니다.
5. 자동 시작이 필요한 경우 헤드유닛을 재부팅한 뒤 Linux 상태와 앱 연결을 다시 확인합니다.

### 목록 및 설정

| 화면 옵션 | 백엔드 값 |
| --- | --- |
| B2C | `Business2Customer` |
| B2B | `Business2Business` |

목록은 앱 패키지명 기준으로 저장됩니다. 시스템 기본 목록과 관리 앱 자체는 보존되며, 일반 새로고침은 저장되지 않은 선택을 덮어쓰지 않습니다. 동시 수정 충돌이 발생하면 먼저 로컬 변경 사항을 기록한 뒤 "다시 불러오기(重载)"로 차량의 최신 목록을 읽고 다시 편집하세요.

추가 목록에서 앱을 제거한다고 해서 Android가 기존 UID allow를 즉시 철회했음을 의미하지는 않습니다. 실제 철회 및 네트워크 차단 결과는 대상 시스템과 앱에서 별도로 확인해야 합니다.

일상적인 목록 추가/삭제는 설정을 수동 편집할 필요 없이 앱을 통해 직접 수행할 수 있습니다. [config.sample.json](config.sample.json)은 하위 설정 형식을 보여주며 `com.autonavi.amapauto`의 B2C 예시 항목을 포함합니다. 이는 현재 실행 중인 설정의 내보내기 파일이 아니므로 기본 배포 시 가져올 필요가 없습니다.

### 연결 및 네트워크 연결 테스트

| 채널 | 주소 / 포트 | 용도 |
| --- | --- | --- |
| 앱 관리 연결 | Android 출발지 포트 `24000–24007` → IVI `50007` | 일반 HTTP 관리 요청, 전용 규칙을 통해 제어 API로 전달 |
| Linux 제어 API | `23003` | 상태 조회, 목록 저장, 재적용; 실제 소켓 출발지 주소 및 포트 검증 |
| 앱 네트워크 테스트 | 일반 출발지 포트 → IVI B2C 프록시 `50007` → 대상 웹사이트 | 관리 앱 자체의 단일 HTTP / HTTPS 요청 검증 |

관리 채널은 Android 내부 IPv6 주소에서 오는 전용 출발지 포트 연결에 대해서만 포워딩을 설정하며, 기존 HTTP 게이트웨이 바이너리와 일반 프록시 경로는 유지합니다. 제어 채널은 일반 HTTP를 사용하므로 TLS, 비밀번호, 페어링 또는 앱 수준 인증이 없으며, 출발지 주소와 포트 검사는 앱 신원 인증과 동일하지 않습니다.

"네트워크 연결 테스트(联网测试)"는 기본적으로 `https://www.example.com/`에 접속합니다. "연결 및 테스트 설정(连接与测试设置)"에 도메인이나 전체 HTTP / HTTPS URL을 저장할 수 있으며, 도메인만 입력하면 자동으로 HTTPS가 붙습니다.

테스트 결과 텍스트를 탭하면 URL, HTTP 상태 코드, 소요 시간, 읽은 바이트 수 및 오류 정보를 확인할 수 있습니다. 테스트는 리다이렉트를 자동 추적하지 않으며 최대 4096바이트까지 읽습니다. HTTP 4xx / 5xx 응답과 전송 실패는 구분하여 표시되며, HTTPS는 Android 시스템 인증서 및 호스트명 검증을 사용합니다.

테스트 결과는 관리 앱 자체의 이번 B2C 요청만을 나타내며, 다른 앱 UID나 B2B 채널의 통신 결과를 대표하지 않고 목록 제어 인터페이스 사용 가능 여부를 의미하지도 않습니다.

### 문제 해결

| 증상 | 점검 및 조치 |
| --- | --- |
| 앱 연결 불가 | Linux에서 `status`를 실행해 `RUNNING` / `READY` 여부와 `--control`로 관리 인터페이스가 활성화되었는지 확인하고, 앱 내 내부 IPv6 주소를 대조 |
| 최초 설치 후 관리 불가 | 정상 설치로 트리거되는 `PACKAGE_ADDED` / RSI 새로고침 체인과 관리 앱 UID 허용 상태 확인 |
| 전용 포트가 일시적으로 사용 중이라 표시 | 잠시 후 재시도; 제어 연결은 `24000–24007` 범위에서 출발지 포트를 순환 바인딩 |
| HTTP 403 반환 | 요청이 예상된 Android 전용 제어 채널을 거치지 않았음; 출발지 주소, 출발지 포트 및 짝을 이루는 포워딩 규칙 확인 |
| HTTP 409 또는 목록 변경 안내 반환 | 저장되지 않은 수정 사항을 먼저 기록한 뒤 차량 목록을 다시 불러오고 재편집·저장 |
| 저장되었으나 동기화되지 않음 | 저장 리비전, 적용 리비전 및 오류 세부 정보 확인; 필요 시 "새로고침(刷新)"을 길게 눌러 재적용 요청 |
| 관리 인터페이스는 정상이나 네트워크 테스트 실패 | 테스트 세부 정보의 상태 코드, 오류 및 대상 URL을 확인하고 일반 B2C 프록시와 대상 사이트 연결성을 별도 점검 |
| 목록에서 제거한 후에도 앱이 통신 가능 | 기존 Android UID allow의 철회 여부를 확인하며 목록 제거만으로 즉시 차단되었다고 보지 말 것 |

### 비활성화, 제거 및 롤백

아래 Linux 명령은 모두 **IVI Linux root shell**의 배포 디렉터리에서 실행합니다.

관리 인터페이스 및 제어 규칙만 끄기:

```sh
./ivi-package-overlay-linux-arm64 control-off
```

Linux 관리형 백엔드 제거:

```sh
./ivi-package-overlay-linux-arm64 uninstall
```

동일 디렉터리의 롤백 스크립트로 롤백을 수행할 수도 있습니다:

```sh
sh rollback.sh
```

`uninstall`과 `rollback.sh`는 두 가지 정리 진입점이므로 필요에 따라 선택하세요. 제거 / 롤백은 이 도구가 생성한 데이터 포워딩 규칙, 제어 규칙 및 SSH 시작 블록을 정리하며 현재 설정과 백업은 유지합니다.

Android 앱을 제거하려면 **PC 터미널**에서 실행합니다:

```sh
adb uninstall com.ivi.whitelist.manager
```

APK만 제거하는 것은 Linux 백엔드 제거를 대신하지 않으며, 위 Linux 정리 역시 APK를 자동으로 제거하지 않습니다.

### 릴리스 노트 및 검증 범위

이 저장소는 사전 빌드된 APK, Linux 백엔드, 설정 예시 및 롤백 스크립트를 배포하며, 소스 코드·빌드 툴체인·서명 개인키 또는 연동 디버깅 스크립트는 포함하지 않습니다. APK 매니페스트는 버전 `1.1.0`, versionCode `2`, minSdk `21`, targetSdk `28`을 선언하며, Linux 백엔드는 정적 링크된 ARM64 실행 파일입니다.

현재 릴리스 설명은 실차 인수 테스트 완료를 의미하지 않습니다. Android UI, 실제 차량 부팅 자동 시작, IPv6 포워딩, UID 허용 및 대상 앱의 실제 네트워크 통신은 대상 기기에서 직접 확인해야 합니다. 패키지 내에는 추가 마이그레이션이나 독립 복구 스크립트가 없습니다.

앱 내 고지: 무료 앱이며 기술 연구 용도로만 사용하고 상업적 이용은 금지됩니다.

## English

### Features

- List the names, icons and package names of apps installed for the current Android user.
- Search by name or package, filter all / added / pending apps, and toggle system app visibility.
- Select B2C or B2B for additional entries, then save and apply changes in a batch.
- Preserve the original system allowlist and the management app itself.
- Inspect connection status, saved and applied revisions, and Android list-fetch counters.
- Keep unsaved selections during a normal refresh and detect concurrent changes; long-press **刷新** (Refresh) to request reapplication.
- Test HTTP / HTTPS connectivity from the management app, with a configurable destination.

The current APK uses Chinese UI labels; the English instructions below include those labels where needed.

### Architecture

These diagrams cover Android APK **1.1.0** and IVI backend **2026-11-12-v7-android-control**. Arrows represent requests, responses or logical calls, and do not necessarily represent separate TCP connections. Check actual runtime behavior with `status` and Android-side verification.

`::99` and `::108` abbreviate the Android address `fd53:7cb8:383:3::99` and IVI address `fd53:7cb8:383:3::108`; `::1` is the IVI IPv6 loopback address. Gateway UID `944` was observed on the paired firmware; the program verifies service / process information at runtime.

#### 1. Overall flow

```mermaid
flowchart TB
    subgraph EDIT["Allowlist editing and persistence"]
        APK["Android management APK<br/>Read installed apps and select packages / APNs"]
        NAT["IVI exact-match forwarding<br/>Android source ports 24000–24007<br/>Destination 50007 → 23003"]
        API["IVI plain HTTP API<br/>GET state / PUT packages / POST apply"]
        SETTINGS["Persistent settings.json<br/>/lge/app_rw/ivi-package-overlay-managed/data"]
        MANAGER["Background manager<br/>Watch revisions and apply requests"]
        APK --> NAT --> API --> SETTINGS --> MANAGER
    end
    subgraph SYNC["System allowlist retrieval"]
        RPS["Android RsiProxyService<br/>System UID 1000"]
        GW["Original rsi-gateway<br/>Android entry point 50005"]
        OVERLAY["Allowlist response overlay<br/>Listen on ::1:23002"]
        ACCOUNT["Original account service<br/>Backend ::108:30002<br/>Original appPackages resource"]
        RPS -->|Count, then fetch the full list| GW
        GW -->|UID 944 to ::108:30002<br/>Exact DNAT to ::1:23002| OVERLAY
        OVERLAY -->|Read the original resource| ACCOUNT
        ACCOUNT -->|Original list| OVERLAY
        OVERLAY -->|Original list + missing extra entries<br/>Consistent count and full response| GW
        GW -->|RSI response| RPS
        MANAGER -->|Build and activate a new generation| OVERLAY
    end
    subgraph APPLY["Android system application"]
        PM["PackageManager<br/>Package name → current UID"]
        NETD["NetworkManagementService → netd<br/>IPv6 access for the UID to IVI 50005–50007"]
        AMS["WHITE_LIST_CHANGED → AMS → ActivityThread<br/>Per-process B2B / B2C properties"]
        APP["Target app network stack"]
        PROXY["Existing IVI business proxies<br/>B2B 50006 / B2C 50007"]
        WEB["Destination website / business server"]
        RPS --> PM
        PM --> NETD
        PM --> AMS
        NETD --> APP
        AMS --> APP
        APP --> PROXY --> WEB
    end
```

The management APK runs under a regular app UID to list installed apps and edit additional entries. The firmware's existing `RsiProxyService` consumes the list, resolves package names to UIDs, and configures system network access and per-process B2B / B2C properties.

#### 2. Saving changes and checking revisions

```mermaid
sequenceDiagram
    participant UI as Android management APK
    participant NAT as IVI exact-match forwarding
    participant API as IVI HTTP API :23003
    participant CFG as data/settings.json
    participant M as Background manager
    UI->>NAT: TCP source port 24000–24007 → IVI :50007
    NAT->>API: DNAT to ::108:23003
    UI->>API: GET /api/v1/state
    API-->>UI: Current list, desiredRevision and apply status
    UI->>API: PUT /api/v1/packages (expectedRevision + packages)
    API->>API: Validate actual source address / port, package, APN and revision
    alt Revision conflict
        API-->>UI: HTTP 409, reload required
    else Matching revision and changed list
        API->>CFG: Back up old settings and write the new list
        API->>M: Request application and wake the manager
        API-->>UI: HTTP 202 + new desiredRevision
    end
    UI->>API: GET /api/v1/state (subsequent polling)
    API-->>UI: appliedRevision / runtime state / list-fetch counters
```

The management API exposes only `GET /api/v1/state`, `PUT /api/v1/packages` and `POST /api/v1/apply`. Saves include `expectedRevision`; conflicts return HTTP 409. Persisting a desired revision and applying it in Android are separate stages. The management APK remains in the B2C list, and response merging preserves original system entries.

#### 3. Merging and retrieving the system list

```mermaid
sequenceDiagram
    participant M as Manager (root)
    participant A as account :30002
    participant O as Overlay ::1:23002
    participant G as rsi-gateway
    participant R as Android RsiProxyService
    M->>A: Read account context, count and paged list
    M->>A: Recheck count, repeat the full read and verify account context
    M->>M: Original list + extra configured entries → consistent snapshot
    M->>O: Start worker and verify READY
    M->>G: Install exact routing, then request refresh (restart gateway if permitted)
    R->>G: Request appPackages count via :50005
    G->>O: Exactly redirect the gateway connection to :30002
    O-->>R: Merged count N + K (returned via gateway)
    R->>G: Request the full list with limit = N + K
    G->>O: Exact-match forwarding
    O-->>R: Full list from the same snapshot (returned via gateway)
```

The original list comes from account's `/colorservicemanagement/appPackages/` resource. The manager verifies account context, counts before and after paging, and content digests from two complete reads before building a consistent snapshot. An original list of N entries plus K actually missing additions yields N + K entries. Existing entries are not duplicated, APN conflicts prevent application, and failures preserve settings for periodic retries.

Data forwarding uses IVI IPv6 `nat OUTPUT`, matching only the gateway UID, destination `::108` and TCP `30002`, with DNAT to `[::1]:23002`. The manager and overlay worker read the source under other UIDs to avoid looping back into the overlay. Only exact list-count / full-list requests are rewritten; other requests pass through, and the original `rsi-gateway` and `account` binaries are retained.

#### 4. Persistence and boot recovery

```mermaid
flowchart LR
    HOOK["Existing firmware boot chain<br/>/lge/app_rw/ssh/boot-hook.sh --serve<br/>root sshd-persistent.service"]
    BOOT["Owned startup block launches in background<br/>ivi-package-overlay boot"]
    UNIT["Verify installation record and program<br/>Rebuild /run/systemd/system/<br/>ivi-package-overlay-managed.service"]
    M["Start manager<br/>Read app_rw settings"]
    DATA["Recreate data worker and exact-match rules"]
    CONTROL["Start HTTP control API and control rules"]
    HOOK --> BOOT --> UNIT --> M
    M --> DATA
    M --> CONTROL
```

The installed program resides at `/lge/app_rw/ivi-package-overlay-managed/ivi-package-overlay-linux-arm64`. In the persistent data directory, `settings.json` stores the list and desired configuration, `install.json` records installation identity and integrity metadata, and `generations/` stores snapshots and transaction records. `/run/systemd/system/ivi-package-overlay-managed.service` is a temporary unit restored by the persistent boot entry on each boot.

`autostartConfigured` / `bootEnabled` indicate that the startup entry is configured; verify actual recovery after a reboot on the target device.

#### 5. Ports and application stages

| Port / range | Location | Purpose |
| --- | --- | --- |
| TCP `50005` | IVI `::108` | Original RSI gateway entry for Android system list and account-resource requests |
| TCP `30002` | IVI `::108` | Original account backend; Android does not fetch the list directly from this port |
| TCP `23002` | IVI `::1` | Allowlist overlay receiving exactly redirected gateway traffic |
| TCP `50006` | IVI `::108` | Existing B2B business proxy |
| TCP `50007` | IVI `::108` | Existing B2C business proxy; management connections matching the source address and port are redirected to `23003` |
| TCP `24000–24007` | Android source ports | Management APK control connection source-port pool |
| TCP `23003` | IVI `::108` | Plain HTTP control API |

Control forwarding uses `nat PREROUTING` to redirect matching requests from `50007` to `23003`, with paired `filter INPUT` / `filter OUTPUT` rules for requests and replies. Installation and cleanup use exact tuples and ownership records.

Android applies two chains: `NetworkManagementService → netd` grants UID-based IPv6 access to IVI ports `50005–50007`; `WHITE_LIST_CHANGED → AMS → ActivityThread` updates process B2B / B2C properties for the customized Java `DefaultProxySelector`. Native network stacks need their own proxy support; destination policies, DNS and external routing remain the responsibility of their respective components.

A successful save, worker `READY`, gateway count / full-list responses and actual target-app connectivity represent separate stages. The list task and control task run independently, so a list-fetch failure alone does not explain a stopped control task. Removing an extra entry does not immediately revoke existing Android UID permissions.

### Requirements

| Environment | Requirement |
| --- | --- |
| IVI Linux | ARM64 / AArch64, a root shell, and the matching firmware's RSI, account, service and IPv6 firewall environment |
| Persistence and boot | Writable `/lge/app_rw` and an existing firmware-invoked root boot chain at `/lge/app_rw/ssh/boot-hook.sh` |
| Head-unit Android | Android 5.0 / API 21 or later; the APK targets API 28 and runs under a regular app UID without Android root |
| Internal network | The paired internal IPv6 path between Android and IVI Linux; default IVI address: `fd53:7cb8:383:3::108` |
| Installation tools | An existing SSH / file-transfer channel for the backend, plus Android Platform Tools on a computer with ADB access to the head unit |

This release is intended for the environment above. Check compatibility before using firmware with different paths, services or network layouts.

### Deployment

#### 1. Upload the Linux backend

Create a release directory in the **IVI Linux root shell**:

```sh
mkdir -p /lge/app_rw/ivi-whitelist-manager-release
```

Use your existing file-transfer channel to upload `ivi-package-overlay-linux-arm64` and `rollback.sh` into this directory. Keep both files together so the rollback wrapper can locate the backend.

#### 2. Enable the backend and management interface

Continue in the **IVI Linux root shell**:

```sh
cd /lge/app_rw/ivi-whitelist-manager-release
chmod 700 ivi-package-overlay-linux-arm64
./ivi-package-overlay-linux-arm64 start --autostart --control
./ivi-package-overlay-linux-arm64 status
```

`start` preserves existing settings and adds the management package, `com.ivi.whitelist.manager`, in advance. `--autostart` configures startup at boot; `--control` enables the Android management channel.

Check that `runtime.state` is `RUNNING` and `control.state` is `READY`. These indicate Linux runtime and control-interface readiness; confirm Android list retrieval and actual connectivity after installing the APK.

Managed data and configuration are stored under `/lge/app_rw/ivi-package-overlay-managed/data`. Startup uses the root `--serve` branch of `/lge/app_rw/ssh/boot-hook.sh`.

#### 3. Install the Android app

In a **computer terminal**, open the directory containing the APK. Confirm that ADB targets the head-unit Android system, then run:

```sh
adb devices
adb install -r ivi-whitelist-manager-1.1.0.apk
adb shell am start -n com.ivi.whitelist.manager/.MainActivity
```

If multiple devices are connected, add `-s SERIAL` to each ADB command. `install -r` installs or updates the app; an update requires a compatible signing identity.

The app connects to `fd53:7cb8:383:3::108` by default. For a different address, open **连接与测试设置** (Connection and test settings) and enter the internal IPv6 address, without an HTTP URL scheme.

The normal `PACKAGE_ADDED` / RSI refresh chain admits the management app's UID after first installation. Adding a package name to the backend list and admitting its Android UID are separate stages.

#### 4. Verify deployment

1. Confirm that the app can read the IVI state and application list.
2. Select an additional app and its B2C / B2B channel, then tap **保存并应用** (Save and apply).
3. Open the synchronization details, check that the saved and IVI-applied revisions match, and inspect Android list-fetch counters.
4. Run **联网测试** (Connectivity test) for the management app, then verify actual business traffic in the target app itself.
5. If boot startup is required, restart the head unit and check Linux status and the app connection again.

### Allowlist and configuration

| UI option | Backend value |
| --- | --- |
| B2C | `Business2Customer` |
| B2B | `Business2Business` |

Entries are stored by package name. Original system entries and the management app remain protected. A normal refresh preserves unsaved selections. On a concurrent-change conflict, record local changes before using **重载** (Reload), then edit the latest list and save again.

Removing an additional entry does not establish that Android has immediately revoked an existing UID allow. Verify revocation and the resulting network behavior separately on the target system and app.

Use the app for routine list changes. [config.sample.json](config.sample.json) illustrates the underlying configuration format and includes a B2C example for `com.autonavi.amapauto`. It is not an export of the active configuration and does not need to be imported for the default deployment.

### Connections and connectivity tests

| Channel | Address / ports | Purpose |
| --- | --- | --- |
| App management connection | Android source ports `24000–24007` → IVI `50007` | Plain HTTP management requests, redirected by dedicated rules to the control API |
| Linux control API | `23003` | State queries, list saves and reapplication; checks the actual socket source address and port |
| App connectivity test | Ordinary source port → IVI B2C proxy `50007` → destination website | A single HTTP / HTTPS request from the management app |

Management forwarding matches the dedicated source-port range from the internal Android IPv6 address. The original HTTP gateway binary and ordinary proxy path are retained. The control channel uses plain HTTP, with no TLS, password, pairing or application-level authentication. Source address and port checks do not authenticate an app's identity.

The default test destination is `https://www.example.com/`. Set a domain or full HTTP / HTTPS URL in **连接与测试设置**; a bare domain is prefixed with HTTPS.

Tap the result text to inspect the URL, HTTP status, elapsed time, bytes read and errors. The test does not automatically follow redirects and reads up to 4096 bytes. HTTP 4xx / 5xx responses are distinguished from transport failures. HTTPS uses Android's system certificate and hostname validation.

The result covers only this management app's B2C request. It does not establish connectivity for other UIDs, the B2B channel or the management API.

### Troubleshooting

| Symptom | Check / action |
| --- | --- |
| App cannot connect | Run `status` on Linux, check `RUNNING` / `READY`, confirm management was enabled with `--control`, and verify the app's internal IPv6 address |
| Management unavailable after first install | Check the normal `PACKAGE_ADDED` / RSI refresh chain and admission of the management app's UID |
| Dedicated ports temporarily busy | Retry shortly; control connections rotate through source ports `24000–24007` |
| HTTP 403 | The request did not use the expected Android control channel; check the source address, source port and paired forwarding rules |
| HTTP 409 or a list-change message | Record unsaved changes, reload the IVI list, then edit and save again |
| Saved changes remain unsynchronized | Inspect saved / applied revisions and error details; long-press **刷新** to request reapplication if needed |
| Management works but the connectivity test fails | Inspect the test status, error and URL, then check the ordinary B2C proxy and destination separately |
| A removed app still has network access | Check revocation of existing Android UID allows; list removal alone does not prove immediate disconnection |

### Disable, uninstall and rollback

Run the following Linux commands from the release directory in the **IVI Linux root shell**.

Disable only the management interface and its control rules:

```sh
./ivi-package-overlay-linux-arm64 control-off
```

Uninstall the managed Linux backend:

```sh
./ivi-package-overlay-linux-arm64 uninstall
```

Alternatively, use the rollback wrapper from the same directory:

```sh
sh rollback.sh
```

Choose `uninstall` or `rollback.sh` as appropriate. Uninstall / rollback removes this tool's data-forwarding rules, control rules and SSH startup block, while retaining current settings and backups.

To uninstall the Android app, run this in a **computer terminal**:

```sh
adb uninstall com.ivi.whitelist.manager
```

Uninstalling the APK does not uninstall the Linux backend. Linux cleanup does not automatically remove the APK either.

### Release notes and verification scope

This repository distributes prebuilt APK and Linux binaries, an example configuration and a rollback wrapper. Source code, the build toolchain, signing private keys and interoperability test scripts are not included. The APK manifest declares version `1.1.0`, versionCode `2`, minSdk `21` and targetSdk `28`; the Linux backend is a statically linked ARM64 executable.

This documentation does not establish completed head-unit acceptance testing. Verify the Android UI, real boot startup, IPv6 forwarding, UID admission and target-app connectivity on the intended device. No additional migration or standalone repair script is included.

The app states that it is free, for technical research only, and not for commercial use.
