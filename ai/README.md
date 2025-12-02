# Panel Search AI

자연어 기반 패널 검색 및 코호트 분석을 위한 AI 서비스

## Overview

Panel Search AI는 LLM(Large Language Model)을 활용하여 자연어 쿼리를 구조화된 검색 필터로 변환하고, 패널 데이터에 대한 시맨틱 검색, 개인화 추천, 코호트 비교 분석 기능을 제공합니다.

### 주요 기능

- **자연어 쿼리 파싱**: 사용자의 자연어 검색어를 구조화된 필터 조건으로 자동 변환
- **하이브리드 검색**: 필터 기반 검색과 벡터 유사도 검색의 조합
- **개인화 추천**: 업종/회원 기반 맞춤형 패널 추천
- **코호트 비교 분석**: 두 코호트 간 통계적 차이 분석 및 인사이트 생성
- **지능형 차트 추천**: 데이터 특성에 맞는 최적의 시각화 차트 자동 선택
- **프로필 생성**: 패널 메타데이터 기반 자연어 프로필 자동 생성
- **해시태그 생성**: 마케팅용 해시태그 자동 생성

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | FastAPI 0.120.0 |
| LLM | Anthropic Claude (Haiku, Sonnet) |
| Embedding | Upstage Embedding API |
| Database | PostgreSQL + pgvector |
| ORM | asyncpg (async) |
| LLM Framework | LangChain 0.3.x |

## Architecture

```
src/
├── api/                    # API Layer
│   ├── routes/             # FastAPI 라우터
│   │   ├── search.py       # 검색 엔드포인트
│   │   ├── recommendations.py  # 추천 엔드포인트
│   │   └── comparison.py   # 비교 분석 엔드포인트
│   └── schemas/            # Request/Response DTO
│
├── services/               # Business Logic Layer
│   ├── search_service.py   # 검색 비즈니스 로직
│   ├── recommendation_service.py  # 추천 로직
│   └── comparison_service.py  # 비교 분석 로직
│
├── repositories/           # Data Access Layer
│   ├── panel_repository.py # 패널 데이터 접근
│   ├── search_history_repository.py  # 검색 이력
│   └── library_repository.py  # 코호트/라이브러리 데이터
│
├── llm/                    # LLM Integration Layer
│   ├── client.py           # LLM 클라이언트 팩토리
│   ├── query_parser.py     # 자연어 쿼리 파싱
│   ├── chart_decider.py    # 차트 추천 로직
│   ├── insight_generator.py  # 인사이트 생성
│   ├── embeddings.py       # 임베딩 서비스
│   └── profile_generator.py  # 프로필/해시태그 생성
│
├── core/                   # Core Utilities
│   ├── config.py           # 환경 설정
│   ├── database.py         # DB 커넥션 풀
│   └── exceptions.py       # 커스텀 예외
│
├── domain/                 # Domain Models
│   ├── enums.py            # 열거형 정의
│   ├── models.py           # 도메인 모델
│   └── schemas.py          # LLM 출력 스키마
│
└── utils/                  # Utilities
    └── constants.py        # 상수 정의

prompts/                    # LLM Prompt Templates
├── parse_query.md          # 쿼리 파싱 프롬프트
├── decide_main_chart.md    # 차트 결정 프롬프트
├── analyze_cohort_insights.md  # 코호트 인사이트 프롬프트
├── extract_patterns.md     # 패턴 추출 프롬프트
├── generate_personalized_recommendations.md  # 추천 프롬프트
├── generate_profile.md     # 프로필 생성 프롬프트
└── generate_hashtags.md    # 해시태그 생성 프롬프트
```

## API Endpoints

### Search API (`/api/search`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/search/` | 자연어/필터 기반 패널 검색 |
| POST | `/api/search/search-result/{search_id}/refine` | 검색 결과 필터 추가 |
| GET | `/api/search/search-result/{search_id}/info` | 검색 결과 상세 조회 |
| GET | `/api/search/available-filters` | 사용 가능한 필터 목록 |

### Recommendations API (`/api/quick-search`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/quick-search/recommendations` | 업종 기반 패널 추천 |
| POST | `/api/quick-search/recommendations/by-member` | 회원 검색 이력 기반 추천 |
| GET | `/api/quick-search/health` | 추천 서비스 상태 확인 |

### Comparison API (`/api/cohort-comparison`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/cohort-comparison/compare` | 두 코호트 비교 분석 |
| GET | `/api/cohort-comparison/metrics` | 비교 가능한 메트릭 목록 |

## Installation

### Prerequisites

- Python 3.11+
- PostgreSQL 14+ with pgvector extension

### Setup

```bash
# 저장소 클론
git clone https://github.com/SW-DiffLens/ai.git
cd ai

# 가상환경 생성 및 활성화
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 의존성 설치
pip install -r requirements.txt

# 환경 변수 설정
cp .env.example .env
# .env 파일 수정
```

### Environment Variables

```env
# LLM API Keys
ANTHROPIC_API_KEY=sk-ant-api03-xxx
UPSTAGE_API_KEY=up_xxx
HELICONE_API_KEY=sk-helicone-xxx

# Member
MEMBER_NAME=your_name

# Database (PostgreSQL + pgvector)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=panel_search
DB_USER=postgres
DB_PASSWORD=your_password
```

## Usage

### 서버 실행

```bash
# 개발 모드 (hot reload)
python main.py

# 또는
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### API 문서

서버 실행 후 아래 URL에서 API 문서를 확인할 수 있습니다:

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

### 검색 예시

```bash
# 자연어 검색
curl -X POST "http://localhost:8000/api/search/" \
  -H "Content-Type: application/json" \
  -d '{"query": "서울에 거주하는 30대 여성", "limit": 50}'

# 필터 기반 검색
curl -X POST "http://localhost:8000/api/search/" \
  -H "Content-Type: application/json" \
  -d '{
    "structured_filters": {
      "age_group": "30대",
      "gender": "여성",
      "region": "서울"
    },
    "limit": 50
  }'
```

## LLM Pipeline

### Query Parsing Flow

```
사용자 쿼리 → QueryParser → 구조화된 필터
     ↓              ↓
"30대 여성"    {"age_group": "30대", "gender": "여성"}
```

### Search Flow

```mermaid
flowchart LR
    A[Query\n자연어] --> B[QueryParser\nLLM]
    B --> C[SearchService\n필터검색]
    C --> D[Vector Search\nEmbedding]
    C --> E[Filter Search\nSQL]
    D --> F[Result\n패널 목록]
    E --> F
```

## Models

| Model | Usage | Provider |
|-------|-------|----------|
| claude-3-5-haiku | 쿼리 파싱, 프로필/해시태그 생성, 빠른 응답 | Anthropic |
| claude-sonnet-4-5 | 인사이트 생성, 복잡한 분석 | Anthropic |
| embedding-query | 시맨틱 검색용 임베딩 | Upstage |

## License

This project is proprietary software. All rights reserved.
