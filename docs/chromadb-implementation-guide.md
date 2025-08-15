# ChromaDB 實作指南

## 技術實作詳細規劃

本文檔提供 ChromaDB 整合的詳細技術實作指南，包含架構設計、程式碼實作和最佳實務。

## 架構設計重構

### 新架構概覽

```
CodeRAG with ChromaDB
├── app.py (Streamlit 前端) - 無變更
├── main.py (主程式) - 輕微調整
├── prompt_flow.py (RAG 流程) - 無變更
└── coderag/
    ├── config.py - 配置更新
    ├── index.py - 完全重寫 (76行 → 30行)
    ├── search.py - 功能增強
    ├── embeddings.py - 無變更
    └── monitor.py - 輕微調整
```

### 數據流重新設計

**Before (FAISS):**
```
文件變更 → 生成嵌入 → 手動新增到FAISS → 手動儲存metadata.npy
查詢 → 生成查詢嵌入 → FAISS搜尋 → 手動關聯metadata → 返回結果
```

**After (ChromaDB):**
```
文件變更 → 生成嵌入 → ChromaDB.add() (自動處理一切)
查詢 → 生成查詢嵌入 → ChromaDB.query() → 返回完整結果
```

## 詳細程式碼實作

### 1. 進階搜尋功能實作

#### 混合搜尋策略
```python
# coderag/search.py - 新增混合搜尋功能

def hybrid_search(query, k=5, semantic_weight=0.7):
    """
    結合語義搜尋和全文搜尋的混合策略
    
    Args:
        query: 搜尋查詢
        k: 結果數量
        semantic_weight: 語義搜尋權重 (0-1)
    """
    collection = load_index()
    
    # 語義搜尋
    query_embedding = generate_embeddings(query)
    semantic_results = collection.query(
        query_embeddings=[query_embedding.flatten().tolist()],
        n_results=k*2  # 取更多結果用於混合
    )
    
    # 全文搜尋
    fulltext_results = collection.query(
        query_texts=[query],
        n_results=k*2
    )
    
    # 結果混合和重新排序
    combined_results = combine_and_rerank(
        semantic_results, 
        fulltext_results, 
        semantic_weight,
        k
    )
    
    return format_results(combined_results)

def combine_and_rerank(semantic_results, fulltext_results, weight, k):
    """混合兩種搜尋結果並重新排序"""
    # 實作混合排序算法
    # 這裡可以使用 RRF (Reciprocal Rank Fusion) 或其他排序策略
    pass
```

#### 智能檔案類型過濾
```python
def search_by_context(query, context_type="all", k=5):
    """
    根據程式碼上下文類型進行搜尋
    
    Args:
        context_type: "functions", "classes", "imports", "comments", "all"
    """
    collection = load_index()
    
    # 根據上下文類型建立過濾條件
    where_conditions = build_context_filter(context_type)
    
    query_embedding = generate_embeddings(query)
    results = collection.query(
        query_embeddings=[query_embedding.flatten().tolist()],
        n_results=k,
        where=where_conditions
    )
    
    return format_results(results)

def build_context_filter(context_type):
    """建立上下文過濾條件"""
    filters = {
        "functions": {"content_type": "function_definition"},
        "classes": {"content_type": "class_definition"},
        "imports": {"content_type": "import_statement"},
        "comments": {"content_type": "documentation"}
    }
    return filters.get(context_type, {})
```

### 2. 效能最佳化實作

#### 批次處理機制
```python
# coderag/index.py - 批次新增功能

class BatchIndexer:
    """批次索引處理器，提升大量檔案處理效能"""
    
    def __init__(self, batch_size=50):
        self.batch_size = batch_size
        self.batch_data = {
            'embeddings': [],
            'documents': [],
            'metadatas': [],
            'ids': []
        }
    
    def add_to_batch(self, embedding, content, filename, filepath):
        """新增項目到批次"""
        relative_path = os.path.relpath(filepath, WATCHED_DIR)
        
        self.batch_data['embeddings'].append(embedding.flatten().tolist())
        self.batch_data['documents'].append(content)
        self.batch_data['metadatas'].append({
            'filename': filename,
            'filepath': relative_path,
            'file_size': len(content),
            'indexed_at': datetime.now().isoformat()
        })
        self.batch_data['ids'].append(relative_path)
        
        # 當批次滿時自動提交
        if len(self.batch_data['embeddings']) >= self.batch_size:
            self.commit_batch()
    
    def commit_batch(self):
        """提交當前批次到 ChromaDB"""
        if not self.batch_data['embeddings']:
            return
            
        collection = load_index()
        collection.add(**self.batch_data)
        
        # 清空批次數據
        for key in self.batch_data:
            self.batch_data[key] = []
            
        logging.info(f"Committed batch of {self.batch_size} documents")

# 在 main.py 中使用批次處理
def full_reindex_with_batch():
    """使用批次處理的完整重新索引"""
    batch_indexer = BatchIndexer(batch_size=50)
    
    for root, _, files in os.walk(WATCHED_DIR):
        for file in files:
            if file.endswith(".py"):
                filepath = os.path.join(root, file)
                try:
                    with open(filepath, 'r', encoding='utf-8') as f:
                        content = f.read()
                    
                    embeddings = generate_embeddings(content)
                    if embeddings is not None:
                        batch_indexer.add_to_batch(embeddings, content, file, filepath)
                        
                except Exception as e:
                    logging.error(f"Error processing {filepath}: {e}")
    
    # 提交剩餘的批次
    batch_indexer.commit_batch()
```

#### 快取機制
```python
# coderag/cache.py - 新增快取層

from functools import lru_cache
import hashlib
import pickle
import os

class SearchCache:
    """搜尋結果快取管理"""
    
    def __init__(self, cache_dir="./cache", max_size=1000):
        self.cache_dir = cache_dir
        self.max_size = max_size
        os.makedirs(cache_dir, exist_ok=True)
    
    def get_cache_key(self, query, k, filters=None):
        """生成快取鍵值"""
        cache_data = f"{query}_{k}_{str(filters)}"
        return hashlib.md5(cache_data.encode()).hexdigest()
    
    def get(self, query, k, filters=None):
        """從快取取得結果"""
        cache_key = self.get_cache_key(query, k, filters)
        cache_file = os.path.join(self.cache_dir, f"{cache_key}.pkl")
        
        if os.path.exists(cache_file):
            try:
                with open(cache_file, 'rb') as f:
                    return pickle.load(f)
            except:
                pass
        return None
    
    def set(self, query, k, results, filters=None):
        """儲存結果到快取"""
        cache_key = self.get_cache_key(query, k, filters)
        cache_file = os.path.join(self.cache_dir, f"{cache_key}.pkl")
        
        try:
            with open(cache_file, 'wb') as f:
                pickle.dump(results, f)
        except Exception as e:
            logging.error(f"Cache write error: {e}")

# 在 search.py 中整合快取
search_cache = SearchCache()

def cached_search(query, k=5, use_cache=True):
    """帶快取的搜尋功能"""
    if use_cache:
        cached_result = search_cache.get(query, k)
        if cached_result:
            return cached_result
    
    # 執行實際搜尋
    results = search_code(query, k)
    
    if use_cache:
        search_cache.set(query, k, results)
    
    return results
```

### 3. 監控和可觀測性

#### 效能監控
```python
# coderag/monitoring.py - 新增效能監控

import time
import psutil
from contextlib import contextmanager

class PerformanceMonitor:
    """效能監控工具"""
    
    def __init__(self):
        self.metrics = {
            'search_times': [],
            'index_times': [],
            'memory_usage': [],
            'error_count': 0
        }
    
    @contextmanager
    def measure_time(self, operation_type):
        """測量操作時間"""
        start_time = time.time()
        start_memory = psutil.Process().memory_info().rss / 1024 / 1024  # MB
        
        try:
            yield
        except Exception as e:
            self.metrics['error_count'] += 1
            logging.error(f"Error in {operation_type}: {e}")
            raise
        finally:
            end_time = time.time()
            end_memory = psutil.Process().memory_info().rss / 1024 / 1024  # MB
            
            duration = end_time - start_time
            memory_delta = end_memory - start_memory
            
            self.metrics[f'{operation_type}_times'].append(duration)
            self.metrics['memory_usage'].append(memory_delta)
            
            logging.info(f"{operation_type} took {duration:.2f}s, memory delta: {memory_delta:.2f}MB")
    
    def get_stats(self):
        """取得效能統計"""
        stats = {}
        for key, values in self.metrics.items():
            if isinstance(values, list) and values:
                stats[key] = {
                    'avg': sum(values) / len(values),
                    'min': min(values),
                    'max': max(values),
                    'count': len(values)
                }
            else:
                stats[key] = values
        return stats

# 全域監控實例
monitor = PerformanceMonitor()

# 在搜尋和索引操作中使用
def monitored_search(query, k=5):
    """帶監控的搜尋功能"""
    with monitor.measure_time('search'):
        return search_code(query, k)

def monitored_add_to_index(embeddings, content, filename, filepath):
    """帶監控的索引新增功能"""
    with monitor.measure_time('index'):
        return add_to_index(embeddings, content, filename, filepath)
```

### 4. 配置管理增強

#### 動態配置
```python
# coderag/config.py - 增強版配置管理

import os
import json
from dataclasses import dataclass
from typing import Optional, Dict, Any
from dotenv import load_dotenv

@dataclass
class ChromaDBConfig:
    """ChromaDB 配置類別"""
    path: str
    collection_name: str
    embedding_dim: int
    distance_function: str = "cosine"  # cosine, l2, ip
    anonymized_telemetry: bool = False
    
    @classmethod
    def from_env(cls):
        return cls(
            path=os.getenv("CHROMADB_PATH", "./chroma_db"),
            collection_name=os.getenv("COLLECTION_NAME", "coderag"),
            embedding_dim=int(os.getenv("EMBEDDING_DIM", 1536)),
            distance_function=os.getenv("DISTANCE_FUNCTION", "cosine"),
            anonymized_telemetry=os.getenv("CHROMADB_TELEMETRY", "false").lower() == "true"
        )

@dataclass
class SearchConfig:
    """搜尋配置類別"""
    default_k: int = 5
    max_k: int = 50
    enable_cache: bool = True
    cache_ttl: int = 3600  # seconds
    enable_hybrid_search: bool = True
    semantic_weight: float = 0.7
    
    @classmethod
    def from_env(cls):
        return cls(
            default_k=int(os.getenv("SEARCH_DEFAULT_K", 5)),
            max_k=int(os.getenv("SEARCH_MAX_K", 50)),
            enable_cache=os.getenv("SEARCH_ENABLE_CACHE", "true").lower() == "true",
            cache_ttl=int(os.getenv("SEARCH_CACHE_TTL", 3600)),
            enable_hybrid_search=os.getenv("ENABLE_HYBRID_SEARCH", "true").lower() == "true",
            semantic_weight=float(os.getenv("SEMANTIC_WEIGHT", 0.7))
        )

# 載入配置
load_dotenv()
chromadb_config = ChromaDBConfig.from_env()
search_config = SearchConfig.from_env()
```

## 最佳實務指南

### 1. 錯誤處理策略

```python
# 健全的錯誤處理
def robust_add_to_index(embeddings, content, filename, filepath):
    """健全的索引新增功能"""
    max_retries = 3
    retry_count = 0
    
    while retry_count < max_retries:
        try:
            collection = load_index()
            
            # 驗證輸入數據
            if embeddings is None or content is None:
                raise ValueError("Invalid input data")
            
            # 執行新增操作
            add_to_index(embeddings, content, filename, filepath)
            logging.info(f"Successfully indexed: {filename}")
            return True
            
        except Exception as e:
            retry_count += 1
            logging.warning(f"Attempt {retry_count} failed for {filename}: {e}")
            
            if retry_count >= max_retries:
                logging.error(f"Failed to index {filename} after {max_retries} attempts")
                return False
            
            time.sleep(2 ** retry_count)  # 指數退避
    
    return False
```

### 2. 記憶體管理

```python
# 大檔案處理的記憶體最佳化
def process_large_file(filepath, chunk_size=1000):
    """處理大檔案時的記憶體最佳化"""
    try:
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # 如果檔案太大，分塊處理
        if len(content) > chunk_size * 1000:  # 1MB threshold
            chunks = [content[i:i+chunk_size*1000] 
                     for i in range(0, len(content), chunk_size*1000)]
            
            for i, chunk in enumerate(chunks):
                chunk_filename = f"{os.path.basename(filepath)}_chunk_{i}"
                embeddings = generate_embeddings(chunk)
                if embeddings is not None:
                    add_to_index(embeddings, chunk, chunk_filename, 
                               f"{filepath}#chunk_{i}")
        else:
            # 正常處理
            embeddings = generate_embeddings(content)
            if embeddings is not None:
                add_to_index(embeddings, content, 
                           os.path.basename(filepath), filepath)
                           
    except MemoryError:
        logging.error(f"Memory error processing {filepath}")
    except Exception as e:
        logging.error(f"Error processing {filepath}: {e}")
```

### 3. 測試策略

```python
# tests/test_chromadb_integration.py
import pytest
import tempfile
import shutil
from unittest.mock import patch, MagicMock

class TestChromaDBIntegration:
    """ChromaDB 整合測試"""
    
    @pytest.fixture
    def temp_chromadb(self):
        """建立臨時 ChromaDB 實例"""
        temp_dir = tempfile.mkdtemp()
        
        with patch('coderag.config.chromadb_config') as mock_config:
            mock_config.path = temp_dir
            mock_config.collection_name = "test_collection"
            yield temp_dir
        
        shutil.rmtree(temp_dir)
    
    def test_index_and_search_integration(self, temp_chromadb):
        """測試索引和搜尋的完整流程"""
        # 清除索引
        clear_index()
        
        # 新增測試數據
        test_files = [
            ("test1.py", "def calculate_sum(a, b): return a + b"),
            ("test2.py", "class DataProcessor: pass"),
            ("test3.py", "import numpy as np")
        ]
        
        for filename, content in test_files:
            embeddings = generate_embeddings(content)
            add_to_index(embeddings, content, filename, f"/tmp/{filename}")
        
        # 測試搜尋
        results = search_code("calculate sum", k=1)
        assert len(results) > 0
        assert "test1.py" in results[0]["filename"]
    
    def test_batch_processing(self, temp_chromadb):
        """測試批次處理效能"""
        batch_indexer = BatchIndexer(batch_size=5)
        
        # 模擬大量檔案
        for i in range(12):  # 會觸發 2 次批次提交 + 1 次剩餘提交
            content = f"def function_{i}(): pass"
            embedding = generate_embeddings(content)
            batch_indexer.add_to_batch(embedding, content, f"file_{i}.py", f"/tmp/file_{i}.py")
        
        batch_indexer.commit_batch()  # 提交剩餘項目
        
        # 驗證所有項目都被索引
        stats = get_collection_stats()
        assert stats["total_documents"] == 12
```

## 部署注意事項

### 1. 容器化支援
```dockerfile
# Dockerfile 調整
FROM python:3.9-slim

WORKDIR /app

# 安裝 ChromaDB 依賴
RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install -r requirements.txt

# ChromaDB 數據目錄
VOLUME ["/app/chroma_db"]

COPY . .

CMD ["python", "main.py"]
```

### 2. 監控告警
```python
# monitoring/alerts.py
def setup_alerts():
    """設定監控告警"""
    alerts = {
        'high_search_latency': lambda: monitor.get_avg_search_time() > 2.0,
        'high_error_rate': lambda: monitor.get_error_rate() > 0.05,
        'low_disk_space': lambda: get_disk_usage() > 0.9
    }
    
    for alert_name, condition in alerts.items():
        if condition():
            send_alert(alert_name)
```

這個實作指南提供了從 FAISS 遷移到 ChromaDB 的完整技術路線圖，包含效能最佳化、錯誤處理、監控和測試策略，確保遷移過程順利且系統品質得到保障。