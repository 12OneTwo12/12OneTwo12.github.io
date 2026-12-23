---
title: ""
toc: true
---
<style>
.content h2:first-of-type {
  margin-top: 0.5rem;
}
.content p:first-of-type {
  margin-top: 0.5rem;
}
.content p:first-of-type + h2 {
  margin-top: 1rem;
}
</style>
## **Contact**

jji042842@gmail.com · [GitHub](https://github.com/12OneTwo12) · [Blog](https://jeongil.dev/ko/blog)

## **Profile**

<!-- PROFILE -->
서버 한 대의 Docker Compose를 대신할 Kubernetes·GitOps 환경을 구축해 롤백 시간을 12분에서 2분으로 줄인 4년 차 DevOps·백엔드 엔지니어입니다.

운영 중인 EKS를 1.33에서 1.37로 한 단계씩 올리고 Ingress를 Gateway API로 전환하며, 노드 교체마다 요청 실패를 측정해 원인을 고쳤습니다.

백엔드에서는 MSA 13개 서비스 중 5개를 직접 만들고 모듈러 모놀리식 재전환을 제안해 클러스터 비용을 36% 줄였고, 아파트 단지 기본정보 API의 응답 시간(P95)을 4,045ms에서 50ms 이하로 낮췄습니다.

앞서 누적 대출 2.5조 원 규모 P2P 금융 플랫폼에서는 정산 로직 통합을 제안·주도해 요구사항 반영 기간을 4주에서 2주로 줄이고, 망분리 환경의 Kubernetes 인프라를 7개월간 단독으로 운영했습니다.
<!-- /PROFILE -->

## **Skills**

| Skill         |                  Experience (Years)                  | Description                                                                       |
|:--------------|:---------------------------------------------:|:----------------------------------------------------------------------------------|
| Kubernetes    | `{{< experience-years start="2023-12-01" >}}` | **Certified - Certified Kubernetes Administrator (CKA)** \| GKE·EKS 구축·운영, NHN Cloud(NKS) 망분리 환경 운영, EKS 1.33→1.37 in-place 업그레이드, Gateway API(Istio) 전환 |
| Terraform     | `{{< experience-years start="2025-07-01" >}}` | IDC→AWS 이전 때 도입(EC2·RDS·VPC), 두 AWS 계정 기존 리소스 import, EKS·Helm·ArgoCD 구성, 코드 밖에서 바뀐 설정의 drift 해소 |
| AWS           | `{{< experience-years start="2025-07-01" >}}` | EKS·EC2·VPC·RDS·DMS \| DMS CDC로 IDC→AWS 무중단 이전, Spot·On-Demand 노드 그룹, IRSA |
| ArgoCD        | `{{< experience-years start="2023-12-01" >}}` | GitOps 배포(개발 자동·운영 수동 Sync), GitHub Actions Self-hosted Runner, Jenkins |
| Grafana       | `{{< experience-years start="2025-04-01" >}}` | Prometheus·Loki·Tempo·OpenTelemetry 모니터링 구축, 가용성 SLI·SLO와 Error Budget·Burn Rate 대시보드 |
| Linux         | `{{< experience-years start="2022-03-06" >}}` | **Certified - Linux Master Level-II**, **AWS Certified Cloud Practitioner (CCP)** \| 서버 설정 및 스크립트 작성 등 운영 경험     |
| Java          | `{{< experience-years start="2023-03-06" >}}` | 금융 플랫폼의 정산·백오피스·배치 시스템 개발 경험                                       |
| Kotlin        | `{{< experience-years start="2023-08-01" >}}` | MSA·모듈러 모놀리식 서비스와 LLM 에이전트 개발의 메인 언어                          |
| Spring Boot   | `{{< experience-years start="2023-03-06" >}}` | REST API, JWT 인증·인가, OpenFeign, JUnit 5·ArchUnit 테스트                          |
| Spring Batch  | `{{< experience-years start="2023-05-01" >}}` | Chunk·Partitioning 전환과 메타데이터 Deadlock 해결 경험                   |
| MySQL         | `{{< experience-years start="2023-03-06" >}}` | **Certified - SQL Developer** \| 쿼리 튜닝, Replication 지연·Collation 문제 해결, RDS MySQL 8.0→8.4 업그레이드 |

## **Work Experience**

### **부톡㈜**
> AI 기반 부동산 중개 플랫폼 (누적 회원 21만 명, 중개 매칭 5만 건) <br>
>*2025.03 ~ Present ({{< work-duration start="2025-03-01" >}})* | DevOps · Back-end Engineer

{{< callout type="info" icon="code" >}}
**주요 기술**: `AWS EKS` `GCP(GKE)` `Terraform` `ArgoCD` `GitHub Actions` `Gateway API(Istio)` `Grafana` `OpenTelemetry` `Kotlin` `Spring Boot` `JPA` `MySQL` `Redis` `OpenAI Responses API`
{{< /callout >}}

- #### **Kubernetes 인프라 구축과 GitOps 배포**
  GKE·ArgoCD로 GitOps 배포 환경을 구축하고 GCP 크레딧 종료에 맞춰 EKS로 이전, **롤백 12분→2분**, **배포 15분→5분**
{{% details title="**자세히 보기**" %}}
- **기간**: 2025.04 ~ 2026.04 | 단독 · 도입 제안과 구축·운영
- **[문제]**
  - MSA 서비스를 Docker Compose로 올린 서버 한 대가 단일 장애 지점이었고, 배포 때 메모리가 모자라 요청을 받던 컨테이너가 OOM Kill로 종료되곤 했음. 배포는 Shell Script(15분), 롤백은 SSH 접속 후 재기동(12분)
- **[주요 기여]**
  - 운영 환경만 있던 서비스에 개발 환경을 따로 구축. [**Managed Kubernetes(GKE)를 도입**]({{< relref "/blog/infrastructure/docker-compose-to-k8s" >}})해 개발 클러스터에서 검증한 뒤 운영에 적용
  - ArgoCD GitOps 배포를 적용해 개발은 자동, 운영은 수동 Sync로 두고, CI는 GitHub Actions Self-hosted Runner로 구성
  - 개발 클러스터에서 파트너 API 타임아웃의 원인(파트너사 방화벽 허용 목록)을 찾아 Cloud NAT 고정 IP로 해결
  - [**JVM Warm-up**]({{< relref "/blog/backend/performance/k8s-jvm-warm-up" >}})으로 배포 직후 첫 요청 지연을 줄이고, Warm-up 동안은 startupProbe로 트래픽 차단
  - [**Terraform으로 구성한 EKS**]({{< relref "/blog/infrastructure/gke-to-eks-migration-after-startup-credits" >}})에서는 무상태 서비스를 Spot, 볼륨을 쓰는 서비스를 On-Demand 노드 그룹에 두고 컨트롤러 IAM은 IRSA로 분리
- **[성과]**
  - **롤백 12분→2분**, **배포 15분→5분**, **배포 직후 첫 요청 1.2~1.4초→0.2초 안팎**
  - 서비스를 여러 노드에 분산, 종료된 컨테이너 자동 복구로 수동 재기동 없앰
  - GKE→EKS **서비스 중단 없이 이전**, Spot 노드 그룹 적용 뒤 클러스터 관련 월 비용을 GKE 때의 절반 아래로 줄임
- **기술**: `GKE`, `AWS EKS`, `ArgoCD`, `GitHub Actions`, `Terraform`, `Helm`, `Docker`
{{% /details %}}

- #### **EKS·MySQL 업그레이드와 Gateway API 전환**
  운영 중인 EKS(1.33→1.37)와 MySQL(8.0→8.4)을 단계적으로 업그레이드하고 Ingress를 Gateway API로 전환
{{% details title="**자세히 보기**" %}}
- **기간**: 2026.09 ~ 2026.11 | 단독 · 계획부터 운영 적용까지
- **[문제]**
  - EKS 1.33·MySQL 8.0 연장 지원 요금과 ingress-nginx 지원 종료로 업그레이드·교체가 필요했지만, 노드 롤링 중 요청이 끊기는지 알 수 없었음
- **[주요 기여]**
  - [**EKS는 Blue-Green 대신 in-place로 1.33→1.37 한 단계씩**]({{< relref "/blog/infrastructure/eks-mysql-end-of-standard-support-upgrade" >}}), MySQL은 개발 DB에서 다운타임을 측정한 뒤 8.0→8.4로 업그레이드
  - Ingress 컨트롤러와 사용자 요청 서비스를 파드 2개·노드 단위 anti-affinity·PDB로 두어 노드 하나가 비어도 다른 파드가 요청을 받게 구성
  - 개발 노드 그룹부터 롤링하며 외부 요청 실패를 측정해 원인(엔드포인트 반영 지연 등)을 찾고, grace period·preStop hook으로 해결
  - 컨트롤러 교체안(Traefik·ALB)과 비교해 [**Gateway API(Istio)**]({{< relref "/blog/infrastructure/eks-node-upgrade-to-1-37-gateway-api" >}})를 고르고, Python 변환·응답 비교 스크립트와 운영 액세스 로그로 검증한 뒤 전환
  - Gateway에는 NLB 헬스 체크와 연동한 Pod readiness gate를 두고 Envoy drain 시간 연장
- **[성과]**
  - EKS 1.37 운영 노드 롤링에서 Gateway 경로 요청 실패 0건
  - EKS 컨트롤 플레인 1.35·MySQL 8.4를 먼저 올려 9월 초부터 연장 지원 요금 중단
  - Gateway API로 호스트 단위 전환 완료, ingress-nginx 컨트롤러와 그 앞의 NLB 제거
- **기술**: `AWS EKS`, `RDS MySQL`, `Gateway API(Istio)`, `Envoy`, `NLB`, `Python`
{{% /details %}}

- #### **AWS 인프라 코드화(Terraform 도입)**
  대부분 콘솔로 관리되던 AWS 인프라를 Terraform 코드로 전환, **IDC→AWS 무중단 이전**
{{% details title="**자세히 보기**" %}}
- **기간**: 2025.07 ~ Present | 단독 · 도입과 운영
- **[문제]**
  - 앱과 DB가 함께 있던 별도 IDC 서버는 하드웨어 접촉 불량으로 간헐적으로 다운
  - 운영 중인 인프라 대부분이 콘솔로 관리되고 문서는 최신이 아니어서, 구성 파악이 어렵고 쓰지 않는 리소스가 남아 있었음
- **[주요 기여]**
  - [**IDC 서버를 AWS로 옮길 때**]({{< relref "/blog/infrastructure/from-on-premises-to-cloud-a-zero-downtime-migration-story" >}}) Terraform을 처음 도입해 EC2·RDS·VPC를 구성하고, DB는 AWS DMS CDC로 동기화
  - [**두 AWS 계정의 기존 리소스**]({{< relref "/blog/infrastructure/gke-to-eks-migration-after-startup-credits" >}})(RDS·보안 그룹·ECR·GuardDuty 등)를 plan에 변경이 없을 때까지 맞춰 import
  - State는 S3 원격 백엔드(버전 관리·KMS 암호화)와 DynamoDB Lock으로 관리, 운영 DB·import 리소스에는 prevent_destroy 적용
  - import한 RDS 보안 그룹의 GKE 허용 포트를 전체 범위에서 3306으로 축소, 쓰지 않던 Kinesis 스트림과 옛 검색 서버 EC2 정리
- **[성과]**
  - **IDC→AWS 무중단 이전**, 두 AWS 계정 운영 리소스와 EKS·Helm·ArgoCD 구성을 코드로 관리하고 코드 밖에서 바뀐 설정의 drift 해소
- **기술**: `Terraform`, `AWS EC2·RDS·VPC`, `AWS DMS`, `S3`, `DynamoDB`, `KMS`
{{% /details %}}

- #### **모니터링 시스템 구축**
  고객 문의로만 알던 장애를 알림으로 먼저 감지해 **장애 감지(MTTD) 평균 41분→2분**
{{% details title="**자세히 보기**" %}}
- **기간**: 2025.04 ~ Present | 단독 · 제안·구축·운영
- **[문제]**
  - 장애를 고객 문의로만 알 수 있었음
  - 도입 뒤에는 ERROR 로그 알림이 재시도로 복구된 실패에도 울렸음
- **[주요 기여]**
  - 모니터링 도입을 제안하고, ELK·Datadog과 비교한 뒤 [**Grafana 스택(Loki·Tempo·Prometheus)**]({{< relref "/blog/infrastructure/building-a-monitoring-system" >}})을 구축. OpenTelemetry Java Agent와 Collector Sidecar로 로그·메트릭·트레이스를 수집
  - 서비스 다운·ERROR 로그·응답 지연·리소스 사용량 기준 알림에 로그 화면 링크를 붙여 메신저로 전송
  - 사용자 기준 가용성 SLI(5xx가 아닌 응답 비율)와 SLO(99.9%)를 정의
  - Ingress 스크랩으로 파드 하나의 값만 잡히던 HTTP 요청 메트릭을 파드별 OTLP push로 바꾸고 [**Error Budget·Burn Rate 대시보드**]({{< relref "/blog/infrastructure/from-observability-to-reliability-slo-error-budget" >}}) 구축
  - 운영 로그를 외부 AI 서비스로 보내지 않게 로컬 LLM이 에러 원인 위치를 찾고(GPU는 Karpenter로 필요할 때만), 조치는 승인해야 실행되게 구성
- **[성과]**
  - **장애 감지(MTTD) 평균 41분→2분**, 자동 복구 포함 **복구(MTTR) 2시간 32분→28분**
  - 가용성 SLO(99.9%) 기준으로 Error Budget 추적
- **기술**: `Grafana`, `Prometheus`, `Loki`, `Tempo`, `OpenTelemetry`, `vLLM`, `OpenCode`, `Karpenter`
{{% /details %}}

- #### **MSA 전환과 모듈러 모놀리식 재전환**
  핵심 도메인 **MSA 무중단 전환**, 모듈러 모놀리식 재전환으로 **파드 26개 이상→5~7개**, **클러스터 비용 36% 절감**
{{% details title="**자세히 보기**" %}}
- **기간**: 2025.04 ~ 2026.02 | 4명 · 13개 서비스 중 5개(정산·매물·매칭 등) 설계·구현, 모듈러 모놀리식 재전환 제안·설계·구현
- **[문제]**
  - 매칭(중개사와 매수·매도 희망자 연결) 로직이 매물 테이블을 직접 JOIN할 만큼 결합도가 높아 도메인을 하나씩 분리할 수 없었음
  - 전환 뒤에는 13개 서비스(파드 26개 이상)의 배포 파이프라인 관리와 장애 추적 부담, 클러스터 비용이 컸음
- **[주요 기여]**
  - 점진 전환으로는 떼어낼 수 없던 도메인(매물·매칭·중개사)을 함께 옮기는 [**부분적 빅뱅**]({{< relref "/blog/architecture/is-gradual-msa-transition-an-illusion" >}})을 제안, 헥사고날 아키텍처로 구현
  - 전환 기간에는 Dual Write로 양쪽 DB에 반영하고 검증 배치로 불일치를 확인, 레거시로 즉시 롤백할 수 있게 유지
  - 개발 환경에서 457ms로 느려진 프로시저(운영 56~70ms)의 원인인 [**Collation 불일치**]({{< relref "/blog/backend/troubleshooting/mysql-collation-performace" >}})를 반영 전에 찾아 42ms로 낮추고 121개 테이블 통일
  - 서비스별 저장소를 [**멀티모듈 모노레포**]({{< relref "/blog/architecture/msa-to-multi-module" >}})로 합친 뒤 [**모듈러 모놀리식 재전환**]({{< relref "/blog/architecture/msa-to-modular-monolith" >}})을 제안·설계·구현. OpenFeign 호출은 모듈 인터페이스 호출로, 분산 트랜잭션은 모듈 안 로컬 트랜잭션으로 교체
  - 알림·배치를 뺀 서비스의 배포 매니페스트를 통합 앱 하나로 합치고, Ingress 라우팅만 바꿔 클라이언트 영향 없이 통합 앱으로 전환
  - 트랜잭션 매니저를 지정하지 않은 `@Transactional` 약 120곳이 `@Primary`로 묶이는 문제를 찾아 8개 모듈에 매니저 지정, ArchUnit으로 재발 방지
- **[성과]**
  - 핵심 도메인 **MSA 무중단 전환**. 모듈러 모놀리식 재전환 때 **배포 단위 13개→3개**, **파드 26개 이상→5~7개**, **클러스터 비용 36% 절감**
  - [**전체 테스트 시간 45분→10분**]({{< relref "/blog/backend/performance/ci-test-build-optimization" >}})(JUnit 5 스레드 병렬화 등)
- **기술**: `Kotlin`, `Spring Boot`, `JPA`, `OpenFeign`, `AWS SNS/SQS`, `MySQL`, `JUnit 5`, `ArchUnit`
{{% /details %}}

- #### **[부톡AI](https://bootalk.co.kr/ai/chat): LLM 기반 대화형 부동산 에이전트**
  Agent Loop를 구현해 **2026.11 웹·앱 출시**, 질문당 **LLM 호출 2.9회→2.3회**
{{% details title="**자세히 보기**" %}}
- **기간**: 2025.08 ~ Present | 2명 · 에이전트 파이프라인 설계·구현
- **[문제]**
  - 직접 설계·운영하던 [**Plan-and-Execute 방식 매물 추천**]({{< relref "/blog/architecture/ai-property-recommendation-system" >}})은 한 번 답하고 끝나, 후속 질문·재검색이 안 되고 중개 의뢰로 이어지지 않았음
- **[주요 기여]**
  - [**Agent Loop**]({{< relref "/blog/architecture/real-estate-integrated-agent" >}})를 Spring AI·LangChain4j 없이 Kotlin으로 구현(Spring AI는 Spring Boot 메이저 업그레이드 필요), 도구 30종 연결
  - LLM·도구 호출을 토큰·지연 시간과 함께 기록해 응답 근거를 추적하고, 프롬프트·도구 변경 전후를 회귀 스크립트와 실제 사용자 질문 모음으로 검증
  - 검색 도구가 필요한 값을 직접 받게 해 도구 호출 한 단계 제거, Elasticsearch 벡터 검색 기반 부동산 문답 RAG 도구 추가
  - 중개 의뢰·알림 등록처럼 실제 처리가 일어나는 동작은 LLM이 제안만 하고 [**사용자 확인 뒤 실행**]({{< relref "/blog/architecture/real-estate-integrated-agent-llm-boundary" >}})(Human-in-the-loop), 반복 횟수·토큰 상한 적용
  - 같은 대화의 동시 요청은 Redis 분산 락으로 막고, 장애·TTL 만료로 락이 풀리면 낙관적 락(`@Version`)으로 한 번 더 검사, 사용자별 Rate Limit 적용
- **[성과]**
  - **2026.11 출시**: 검색·시세·중개보수 계산부터 중개 의뢰·알림 등록까지 한 대화에서 이어짐. 운영 대화 첫 질문 기준 **질문당 LLM 호출 2.9회→2.3회**
  - **운영 입력 토큰의 프롬프트 캐시 적중 89%**(시스템 프롬프트·도구 정의 순서 고정)
- **기술**: `Kotlin`, `Spring Boot`, `OpenAI Responses API(Tool Calling)`, `Elasticsearch`, `MySQL`, `Redis`
{{% /details %}}

- #### **API·쿼리·배치 성능 개선**
  아파트 단지 기본정보 API **P95 4,045ms→50ms 이하**, 거래량 랭킹 API **P95 1,900~2,400ms→95ms**
{{% details title="**자세히 보기**" %}}
- **기간**: 2025.12 ~ 2026.11 | 2명 · 원인 분석·구현
- **[문제]**
  - P95가 수 초이던 API와 느린 사용자 알림 배치가 있었음
- **[주요 기여]**
  - [**원인을 트레이스·EXPLAIN으로 먼저 확인**]({{< relref "/blog/backend/performance/backend-api-performance-optimization" >}})
  - 요청마다 6개 테이블을 JOIN하던 아파트 단지 기본정보 API에 Cache-Aside(Redis 장애 시 DB 폴백) 적용
  - 캐시가 안 되던 좌표 기반 지도 조회를 [**타일 API**]({{< relref "/blog/backend/performance/making-map-queries-cacheable-with-tiles" >}})로 바꾸고 웹 조회 시점도 고침
  - 거래량 랭킹 API의 Non-sargable 조건 수정
  - 사용자 알림 배치의 N+1을 일괄 조회로 수정
- **[성과]**
  - 아파트 단지 기본정보 API **P95 4,045ms→50ms 이하**
  - 드래그 이동 후 **마커 표시 739~1,063ms→9~124ms**(운영 웹 실측)
  - 거래량 랭킹 API **P95 1,900~2,400ms→95ms**
  - 사용자 알림 배치(동료의 쿼리 개선과 함께): **평균 50분→21분**, **최대 87분→25분**
- **기술**: `Kotlin`, `Spring Boot`, `JPA`, `QueryDSL`, `MySQL`, `Redis`, `Spring Batch`, `Grafana`, `Tempo`
{{% /details %}}

- #### **인증·인가와 결제 연동**
  전 API 공통 JWT 인증·인가, Refresh Token Rotation, 토스페이먼츠·iOS 인앱결제 연동
{{% details title="**자세히 보기**" %}}
- **기간**: 2026.01 ~ Present | 2명 · 설계·구현
- **[문제]**
  - Refresh Token Rotation에서 동시 재발급이 탈취로 판정될 수 있었음
  - 유료 기능에는 결제 한 건의 중복 사용을 막을 검증이 필요했음
- **[주요 기여]**
  - JWT 인증·인가를 전 API에 적용(어노테이션 기반 RBAC, 어노테이션이 없으면 인증 요구). 사용자 식별자는 토큰에서만 꺼내 요청 값 변조 차단
  - Refresh Token Rotation에서 동시 재발급의 Race Condition을 비관적 락과 Grace Period로 해결. 재사용 감지 시 토큰 패밀리 폐기
  - OAuth 2.0 소셜 로그인 계정 연동·해제(Account Linking) 개발
  - 토스페이먼츠와 iOS 인앱결제(App Store Server API, JWS 서명 검증) 연동. 승인 때 주문에 저장한 구매 항목과 대조, 재승인은 멱등 처리
- **[성과]**
  - 동시 재발급의 Race Condition 해결, 결제 한 건의 중복 사용 차단
- **기술**: `Kotlin`, `Spring Boot`, `JWT`, `MySQL`, `Redis`, `토스페이먼츠`, `App Store Server API`
{{% /details %}}

---

### **㈜헬로핀테크**
> 온라인투자연계금융(P2P) 플랫폼 (누적 대출 2.5조 원) <br>
>*2023.03 ~ 2025.03 (2년)* | Back-end Developer

{{< callout type="info" icon="code" >}}
**주요 기술**: `Java` `Spring Boot` `Spring Batch` `JPA` `QueryDSL` `MyBatis` `MySQL` `Redis(Redisson)` `Kubernetes(NHN Cloud NKS)` `Jenkins` `ArgoCD`
{{< /callout >}}

- #### **망분리 금융 환경 인프라 운영**
  망분리 환경의 Kubernetes와 Jenkins·ArgoCD 배포를 **7개월간 단독 운영**
{{% details title="**자세히 보기**" %}}
- **기간**: 2023.12 ~ 2024.07 | 단독 · 운영 담당
- **[문제]**
  - latest 태그의 APM 에이전트 init 컨테이너 이미지를 받지 못해 전 서비스 배포가 막혔음
  - HPA 스케일 인 뒤 `@Async` 작업이 사라지고, 파드 교체 때 세션이 유실됐음
- **[주요 기여]**
  - 인프라 운영을 자원해 한 달 인수인계 뒤 망분리 환경의 Kubernetes(NHN Cloud NKS)와 Jenkins·ArgoCD 배포를 단독 운영
  - 전 서비스 배포를 맡고, FortiGate 방화벽 정책과 VPN·OfficeKeeper 계정, DBSAFER 접속 승인 절차 운영
  - 배포가 막힌 장애에서 해당 init 컨테이너를 내려 배포를 복구하고, 이미지 버전 고정
  - `@Async` 작업이 사라지는 원인을 파드 종료 로그로 좁혀, Tomcat Graceful Shutdown이 응답까지만 기다리는 것을 확인
  - `@Async` 스레드 풀이 종료 신호 뒤 남은 작업을 마칠 때까지 기다리게 하고([**Graceful Shutdown**]({{< relref "/blog/backend/troubleshooting/graceful-shutdown-async" >}})), 파드 교체 때 유실되던 세션은 Redis로 공유
- **[성과]**
  - 전 서비스 배포 복구, HPA 스케일 인과 파드 교체 때 `@Async` 작업과 세션 유실 방지
- **기술**: `Kubernetes(NHN Cloud NKS)`, `Jenkins`, `ArgoCD`, `FortiGate`, `Redis`
{{% /details %}}

- #### **정산 리뉴얼**
  정산 로직을 단일 정산 서버로 통합해 **요구사항 반영 기간 평균 4주→2주**
{{% details title="**자세히 보기**" %}}
- **기간**: 2024.06 ~ 2025.03 | 4명 · 제안·설계·구축 주도
- **[문제]**
  - 투자자에게 원금·이자를 나눠 주는 정산 로직이 서버 3대와 Stored Procedure 13개·Function 11개에 나뉘어 수정 범위가 넓었고, 동시 호출 시 정산 데이터 일부가 오염됐음
- **[주요 기여]**
  - 단일 정산 서버 통합을 제안하고, 채택 뒤 점진적 전환으로 설계
  - 로직을 하나씩 옮길 때마다 기존 프로시저와 새 서버의 결과를 대조, 중복 차감·중복 지급은 Redisson 분산 락으로 방지
  - PR 없이 dev 브랜치에 직접 병합하던 팀에 PR 기반 코드 리뷰와 [**Git Flow**]({{< relref "/blog/culture/git-flow-introduction" >}})를 제안해 도입, 리뷰 의견에는 P1~P5 중요도 표시
- **[성과]**
  - **요구사항 반영 기간 평균 4주→2주**(티켓 완료 기준)
  - 기존 프로시저 결과와 대조해 불일치 없음, 동시 호출 시 정산 데이터가 오염되던 문제는 정산 서버 통합 뒤 재발 없음
- **기술**: `Java`, `Spring Boot`, `JPA`, `MySQL`, `Redisson`
{{% /details %}}

- #### **백오피스 장애 해결과 성능 개선**
  커넥션 고갈 장애 해결, 주택 시세 외부 API **평균 응답 5.1초→1.3초**
{{% details title="**자세히 보기**" %}}
- **기간**: 2023.04 ~ 2025.03 | 4명 · 원인 분석·구현
- **[문제]**
  - 운영 백오피스에 커넥션 고갈 장애, 저장 직후 조회 불일치, 평균 5.1초가 걸리는 주택 시세 외부 API가 있었음
- **[주요 기여]**
  - 요청마다 커넥션 2개를 잡아 풀이 고갈되던 [**HikariCP Deadlock**]({{< relref "/blog/backend/troubleshooting/hikaricp-deadlock-with-jpa-mybatis" >}})을 풀 크기 1로 재현해 원인(OSIV와 JPA·MyBatis 혼용)을 찾고 혼용을 제거
  - [**Replication 지연**]({{< relref "/blog/backend/troubleshooting/db-replication-lag" >}})으로 생긴 저장 직후 조회 불일치를 Master 조회 AOP로 해결(Read-your-writes)
  - 주택 시세 외부 API에 [**Cache-Aside**]({{< relref "/blog/backend/performance/look-aside-cache-api-perf" >}})를 적용(대출 한도 심사는 원본 조회 유지)
- **[성과]**
  - **주택 시세 외부 API 호출 76% 감소**, **평균 응답 5.1초→1.3초**
- **기술**: `Java`, `Spring Boot`, `JPA`, `QueryDSL`, `MyBatis`, `Redis`, `MySQL`
{{% /details %}}

- #### **예치금 잔고 정합성 검증 배치의 Chunk·Partitioning 전환**
  가장 긴 트랜잭션 **22분→0.01초 수준**, **평균 처리 시간 13.3분→4.8분**
{{% details title="**자세히 보기**" %}}
- **기간**: 2023.05 ~ 2024.12 | 3명 · 원인 규명, 전환 제안·기술 결정·코드 리뷰
- **[문제]**
  - 투자자가 미리 넣어 둔 예치금 잔고를 은행 잔고와 대조하는 기존 배치가, 최대 22분 단일 트랜잭션의 MVCC 스냅샷 고정 때문에 잘못된 불일치 알림을 냈음
- **[주요 기여]**
  - 잘못된 불일치 알림의 원인(MVCC 스냅샷 고정)을 규명하고 [**Chunk·Partitioning 전환**]({{< relref "/blog/backend/performance/spring-batch-tasklet-to-chunk" >}})을 제안, 팀원 2명과 전환
  - 진행 중이던 PHP·Crontab 배치의 Spring Batch 전환에서 난 [**메타데이터 Deadlock**]({{< relref "/blog/backend/troubleshooting/spring-batch-job-deadlock" >}})을 JobRepository 격리 수준 변경으로 해결(일부 배치 이전)
- **[성과]**
  - 실행 중 들어온 입금을 거의 실시간으로 반영(**가장 긴 트랜잭션 22분→0.01초 수준**)
  - **평균 처리 시간 13.3분→4.8분**
- **기술**: `Java`, `Spring Boot`, `Spring Batch`, `JPA`, `MySQL`
{{% /details %}}

## **Side Project**

#### **Upvy** - 교육용 숏폼 영상 플랫폼
> *2025.10 ~ Present* | [App Store](https://apps.apple.com/app/upvy/id6756291696) | [Play Store](https://play.google.com/store/apps/details?id=com.upvy.app) | [GitHub](https://github.com/12OneTwo12/upvy)

- **개요**: 스크롤 시간을 학습 시간으로 전환하는 교육용 숏폼 플랫폼
- **기술**: `Kotlin` `Spring WebFlux` `R2DBC` `React Native` `Vertex AI`
- **특징**: 1인 개발 · App Store 출시 및 운영 중 · 79% test coverage
- **주요 구현**: AI 기반 YouTube 영상 자동 편집 파이프라인 (Vertex AI Gemini + Speech-to-Text)

## **Education**

- **한국방송통신대학교** 컴퓨터과학과 편입, 재학 중 (2025.03 ~ Present)
- **학점은행제** 컴퓨터공학 전공 학점 이수 (2022.11 ~ 2024.10)
- **호치민시한국국제학교** 졸업 (2014.03 ~ 2017.02)

## **Certificate**

- **[ISTQB CTFL]({{< relref "/blog/reflection/istqb-ctfl" >}})** \| ISTQB / 2026.04
- **[Certified Kubernetes Administrator (CKA)](https://www.credly.com/badges/e357623d-2e5c-4c5c-aed9-d3e90f06aa56/public_url)** \| CNCF / 2025.11
- **리눅스마스터 2급** \| KAIT / 2024.10
- **[Certified Cloud Practitioner (CCP)](https://www.credly.com/badges/924d4107-fbcb-4a48-abed-7f42266ae34f/public_url)** \| AWS / 2024.08
- **SQLD** \| 한국데이터산업진흥원 / 2022.12

## **Activity**

- **오픈소스**: Spring Security Javadoc 개선 기여 [PR#16216](https://github.com/spring-projects/spring-security/pull/16216) (2024.12)
- **기술 스터디**: [백엔드 아티클 스터디](https://minnim1010.notion.site/6af63324e8614108bf32b0c2f5a1c87c) (2023.08 ~ 2026.10)
- **교육**: [빅데이터 기반 지능형SW 및 MLOps 개발자 양성 과정](https://inthiswork.com/archives/105995) (2022.07 ~ 2022.12)
