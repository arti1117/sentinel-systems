# Sentinel Systems — 실시간 교통·돌발·이상징후 관제 및 사고범위 예측 시스템

전국 고속도로·국도(**국토교통부 ITS 국가교통정보센터**)와 서울시 주요 도로(**서울 열린데이터광장 TOPIS**)의 실시간 공공데이터를 수집·정규화해 구간별 도로 소통 현황을 관제하는 공간·실시간 처리 프로젝트다. 현재 **`Phase 1(도로현황)`이 구현·검증 완료**된 상태이며 `Phase 2~4`(돌발상황·이상징후·사고범위 예측)는 패키지 골격만 분리한 향후 확장 로드맵이다.

---

## 시스템 구성 및 구현 상태

| 단계 | 상태 | 모듈 패키지 | 구현 및 설계 범위 | 연동 공공데이터 소스 |
|---|---|---|---|---|
| **Phase 1. 도로현황** | **구현 완료** | `com.sentinel.traffic` | 전국 고속도로·국도(ITS)와 서울시 도로(TOPIS)의 실시간 구간 소통 속도를 수집·통합하고 도로 종별(고속도로·도심도로) 기준에 따라 소통 등급(`SMOOTH`/`SLOW`/`CONGESTED`/`UNKNOWN`)을 정규화해 실시간 현황과 요약 통계를 산출·표시한다(월 쿼터 보호용 로컬 실측 캐시 및 수동 갱신 제어 적용). | 국토부 ITS 소통정보 API + 서울시 TOPIS 실시간 도로 소통 API |
| **Phase 2. 돌발상황** | 로드맵 *(미착수)* | `com.sentinel.incident` | 사고·공사·차량고장·통제 등 실시간 돌발상황 수집, 인근 도로 CCTV 스트림 매핑 및 중복 제보 병합(`ACTIVE → 갱신 → CLEARED`) 확장 예정. | 국토부 ITS 돌발/CCTV API + 서울시 TOPIS 돌발정보 API |
| **Phase 3. 이상징후 (기상 + 인구)** | 로드맵 *(미착수)* | `com.sentinel.anomaly` | 실시간 도로 현황 위에 기상 악화(강수·적설·결빙·안개)와 유동인구 혼잡도를 결합해 급격한 감속·밀집 복합 위험 구간 탐지 예정. | 기상청 초단기실황 API + 서울시 실시간 도시데이터 API |
| **Phase 4. 사고범위예측** | 로드맵 *(미착수)* | `com.sentinel.prediction` | 사고·이상징후 발생 구간으로부터 인접 상류 도로 구간(`Link`)과 주변 권역으로 정체가 번지는 시간대별·반경별 파급 범위 예측 예정. | PostGIS 공간 도로망 그래프 + 축적 소통·사고 이력 |

---

## 기술 스택 (Phase 1 구현 기준)

| 계층 | 기술 스택 | 역할 |
|---|---|---|
| **Frontend Server** | **React 19 · TypeScript · Vite · Leaflet** (`frontend/`, `port: 5173`) | 실시간 도로 노선 정밀 지도 렌더링, 출처·상태 필터링, 쿼터 보호용 단일/전체 수동 API 갱신 제어 |
| **Backend API Server** | **Java 21 LTS (Virtual Threads) · Spring Boot 3.4.3 · Gradle (Kotlin DSL)** (`port: 8080`) | 다중 공공 API(ITS + TOPIS) 수집·정규화, 로컬 실측 캐시(`.sentinel-live-cache.json`) 관리, REST API 서빙 |
| **Spatial & Relational DB** | **PostgreSQL 16 + PostGIS** (`JdbcTemplate` + `GIST` 공간 인덱스 · JTS `STRtree` 폴백) | 도로 중심선(`road_sections`, `SRID 4326`) 적재 및 BBox 교차 구간 공간 질의 |
| **In-Memory State & Cache** | **Redis 7.4** (`Spring Data Redis` Lua 원자 갱신 + `ConcurrentHashMap`) | 타임스탬프 단조 비교 기반 실시간 도로현황 최신 스냅샷 유지 및 역순 덮어쓰기(Lost Update) 방어 |
| **Quality & Testbed** | **JUnit 5 · AssertJ · Spring MockMvc** | 이기종 공공데이터 정규화·결측치/역전 BBox 방어·동시성 상태 갱신 단위 및 API 슬라이스 테스트 |

---

## 실행 및 검증 명령어

```bash
# 1. 전체 시스템(PostGIS 16 + Redis 7.4 + Backend + Frontend) 컨테이너 통합 기동
#    - Frontend (Nginx + React SPA): http://localhost:5173
#    - Backend API Server:           http://localhost:8080
#    - PostGIS 16:                   localhost:5432
#    - Redis 7.4:                    localhost:6379
docker compose up -d --build
docker compose ps

# 2. 방어적 TDD(Fail-First Defensive TDD) 전체 테스트 스위트 실행
./gradlew test --no-daemon
```
