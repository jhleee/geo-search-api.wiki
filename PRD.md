PRD

## 시스템 아키텍처

### 1. 데이터 구조

```python
# SQLite 테이블 구조
CREATE TABLE locations (
    id INTEGER PRIMARY KEY,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    tags TEXT,  -- JSON 배열로 저장
    description TEXT,
    embedding_id INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

# FTS5 전문 검색용 가상 테이블
CREATE VIRTUAL TABLE locations_fts USING fts5(
    description, tags, content=locations
);

# 공간 인덱싱용 R-tree
CREATE VIRTUAL TABLE locations_rtree USING rtree(
    id, min_lat, max_lat, min_lon, max_lon
);
```

### 2. 핵심 스택
- **임베딩 모델**: sentence-transformers의 `all-MiniLM-L6-v2` (22MB, 384차원)
- **벡터 검색**: FAISS의 IVFFlat 인덱스 (메모리 효율적)
- **데이터베이스**: SQLite with FTS5 + R-tree
- **웹 프레임워크**: FastAPI (비동기 지원)

### 4. 성능 최적화 팁

1. **배치 처리**: 대량 삽입 시 트랜잭션으로 묶어 처리
2. **인덱스 압축**: FAISS의 PQ (Product Quantization) 사용 고려
3. **캐싱**: 자주 검색되는 결과는 메모리에 캐싱
4. **비동기 처리**: FastAPI와 함께 사용 시 async/await 활용
