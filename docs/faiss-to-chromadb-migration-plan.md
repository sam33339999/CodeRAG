# FAISS 到 ChromaDB 遷移計劃

## 遷移概述

本文檔提供從 FAISS 向量資料庫遷移到 ChromaDB 的詳細步驟和實作指南。

## 遷移策略

### 階段性遷移方法
1. **準備階段**: 安裝依賴，設定新環境
2. **實作階段**: 重寫核心元件
3. **測試階段**: 功能驗證和效能測試
4. **部署階段**: 平滑切換和數據遷移

## 詳細遷移步驟

### 步驟 1: 依賴套件更新

#### 修改 `requirements.txt`
```diff
- faiss-cpu==1.8.0.post1
+ chromadb==0.4.22
```

#### 安裝新依賴
```bash
pip install chromadb
pip uninstall faiss-cpu  # 可選：移除舊依賴
```

### 步驟 2: 配置檔案調整

#### 修改 `coderag/config.py`

**Before (FAISS 版本):**
```python
# FAISS 相關配置
EMBEDDING_DIM = int(os.getenv("EMBEDDING_DIM", 1536))
FAISS_INDEX_FILE = os.getenv("FAISS_INDEX_FILE", os.path.join(WATCHED_DIR, 'coderag_index.faiss'))
```

**After (ChromaDB 版本):**
```python
# ChromaDB 相關配置
CHROMADB_PATH = os.getenv("CHROMADB_PATH", os.path.join(WATCHED_DIR, 'chroma_db'))
COLLECTION_NAME = os.getenv("COLLECTION_NAME", "coderag_collection")
EMBEDDING_DIM = int(os.getenv("EMBEDDING_DIM", 1536))  # 保留以供參考
```

### 步驟 3: 核心索引模組重寫

#### 新的 `coderag/index.py`

**完全重寫的實作:**
```python
import os
import chromadb
from chromadb.config import Settings
from coderag.config import CHROMADB_PATH, COLLECTION_NAME, WATCHED_DIR
import logging

# 初始化 ChromaDB 客戶端
client = chromadb.PersistentClient(
    path=CHROMADB_PATH,
    settings=Settings(anonymized_telemetry=False)
)

# 全域集合變數
collection = None

def initialize_collection():
    """初始化或取得 ChromaDB 集合"""
    global collection
    try:
        collection = client.get_or_create_collection(
            name=COLLECTION_NAME,
            metadata={"description": "CodeRAG code embeddings"}
        )
        logging.info(f"ChromaDB collection '{COLLECTION_NAME}' initialized")
        return collection
    except Exception as e:
        logging.error(f"Failed to initialize ChromaDB collection: {e}")
        raise

def clear_index():
    """清除索引和所有資料"""
    global collection
    try:
        # 刪除現有集合
        client.delete_collection(COLLECTION_NAME)
        logging.info(f"Deleted ChromaDB collection: {COLLECTION_NAME}")
        
        # 重新建立集合
        collection = initialize_collection()
        logging.info("ChromaDB collection cleared and reinitialized")
    except Exception as e:
        logging.error(f"Error clearing ChromaDB collection: {e}")
        # 如果集合不存在，直接建立新的
        collection = initialize_collection()

def add_to_index(embeddings, full_content, filename, filepath):
    """新增文件到索引"""
    global collection
    if collection is None:
        initialize_collection()
    
    try:
        # 轉換絕對路徑為相對路徑
        relative_filepath = os.path.relpath(filepath, WATCHED_DIR)
        
        # 準備資料
        embedding_list = embeddings.flatten().tolist() if embeddings.ndim > 1 else embeddings.tolist()
        
        # 新增到 ChromaDB
        collection.add(
            embeddings=[embedding_list],
            documents=[full_content],
            metadatas=[{
                "filename": filename,
                "filepath": relative_filepath,
                "absolute_path": filepath
            }],
            ids=[relative_filepath]  # 使用相對路徑作為唯一 ID
        )
        
        logging.info(f"Added to ChromaDB: {filename}")
        
    except Exception as e:
        logging.error(f"Error adding to ChromaDB index: {e}")
        raise

def save_index():
    """ChromaDB 自動持久化，此函數保留以維持介面相容性"""
    logging.info("ChromaDB automatically persists data - no manual save needed")

def load_index():
    """載入索引（ChromaDB 自動載入）"""
    global collection
    if collection is None:
        initialize_collection()
    return collection

def get_metadata():
    """取得所有元資料（相容性函數）"""
    global collection
    if collection is None:
        initialize_collection()
    
    try:
        # 取得所有資料
        results = collection.get()
        return results['metadatas'] if results['metadatas'] else []
    except Exception as e:
        logging.error(f"Error getting metadata: {e}")
        return []

def get_collection_stats():
    """取得集合統計資訊"""
    global collection
    if collection is None:
        initialize_collection()
    
    try:
        count = collection.count()
        return {
            "total_documents": count,
            "collection_name": COLLECTION_NAME,
            "storage_path": CHROMADB_PATH
        }
    except Exception as e:
        logging.error(f"Error getting collection stats: {e}")
        return {"total_documents": 0}

# 初始化集合
initialize_collection()
```

### 步驟 4: 搜尋模組調整

#### 修改 `coderag/search.py`

**Before (FAISS 版本):**
```python
import numpy as np
from coderag.index import load_index, get_metadata
from coderag.embeddings import generate_embeddings

def search_code(query, k=5):
    """Search the FAISS index using a text query."""
    index = load_index()
    query_embedding = generate_embeddings(query)

    if query_embedding is None:
        print("Failed to generate query embedding.")
        return []

    distances, indices = index.search(query_embedding, k)

    results = []
    for i, idx in enumerate(indices[0]):
        if idx < len(get_metadata()):
            file_data = get_metadata()[idx]
            results.append({
                "filename": file_data["filename"],
                "filepath": file_data["filepath"],
                "content": file_data["content"],
                "distance": distances[0][i]
            })
    return results
```

**After (ChromaDB 版本):**
```python
import numpy as np
from coderag.index import load_index
from coderag.embeddings import generate_embeddings
import logging

def search_code(query, k=5, use_full_text=False):
    """
    使用 ChromaDB 搜尋程式碼
    
    Args:
        query: 搜尋查詢
        k: 返回結果數量
        use_full_text: 是否使用全文搜尋（ChromaDB 新功能）
    """
    try:
        collection = load_index()
        
        if use_full_text:
            # 使用全文搜尋（ChromaDB 特有功能）
            results = collection.query(
                query_texts=[query],
                n_results=k
            )
        else:
            # 使用向量搜尋（原有邏輯）
            query_embedding = generate_embeddings(query)
            
            if query_embedding is None:
                logging.error("Failed to generate query embedding")
                return []
            
            # 轉換嵌入格式
            embedding_list = query_embedding.flatten().tolist() if query_embedding.ndim > 1 else query_embedding.tolist()
            
            results = collection.query(
                query_embeddings=[embedding_list],
                n_results=k
            )
        
        # 格式化結果以維持介面相容性
        formatted_results = []
        if results['documents'] and results['documents'][0]:
            for i in range(len(results['documents'][0])):
                metadata = results['metadatas'][0][i] if results['metadatas'] and results['metadatas'][0] else {}
                formatted_results.append({
                    "filename": metadata.get("filename", "unknown"),
                    "filepath": metadata.get("filepath", "unknown"),
                    "content": results['documents'][0][i],
                    "distance": results['distances'][0][i] if results['distances'] else 0.0,
                    "id": results['ids'][0][i] if results['ids'] else ""
                })
        
        return formatted_results
        
    except Exception as e:
        logging.error(f"Error in ChromaDB search: {e}")
        return []

def search_with_metadata_filter(query, k=5, file_extension=None, directory_filter=None):
    """
    ChromaDB 的進階搜尋功能 - 支援元資料過濾
    """
    try:
        collection = load_index()
        query_embedding = generate_embeddings(query)
        
        if query_embedding is None:
            return []
        
        # 建立過濾條件
        where_clause = {}
        if file_extension:
            where_clause["filename"] = {"$regex": f".*\\.{file_extension}$"}
        if directory_filter:
            where_clause["filepath"] = {"$regex": f".*{directory_filter}.*"}
        
        embedding_list = query_embedding.flatten().tolist()
        
        results = collection.query(
            query_embeddings=[embedding_list],
            n_results=k,
            where=where_clause if where_clause else None
        )
        
        # 格式化結果
        formatted_results = []
        if results['documents'] and results['documents'][0]:
            for i in range(len(results['documents'][0])):
                metadata = results['metadatas'][0][i]
                formatted_results.append({
                    "filename": metadata.get("filename", "unknown"),
                    "filepath": metadata.get("filepath", "unknown"),
                    "content": results['documents'][0][i],
                    "distance": results['distances'][0][i],
                    "id": results['ids'][0][i]
                })
        
        return formatted_results
        
    except Exception as e:
        logging.error(f"Error in filtered search: {e}")
        return []
```

### 步驟 5: 環境變數更新

#### 更新 `example.env`
```bash
# OpenAI API Configuration
OPENAI_API_KEY=sk-1234567890abcdefghijklmnopqrstuvwxyz1234
OPENAI_EMBEDDING_MODEL=text-embedding-ada-002
OPENAI_CHAT_MODEL=gpt-4

# Project Directory Configuration
WATCHED_DIR=/home/user/projects/my_codebase

# ChromaDB Configuration (取代 FAISS)
CHROMADB_PATH=/home/user/projects/coderag/chroma_db
COLLECTION_NAME=coderag_collection
EMBEDDING_DIM=1536
```

### 步驟 6: 測試檔案更新

#### 新的 `tests/test_chromadb.py`
```python
import pytest
import tempfile
import os
from coderag.index import initialize_collection, add_to_index, clear_index, get_collection_stats
from coderag.search import search_code
import numpy as np

def test_chromadb_initialization():
    """測試 ChromaDB 初始化"""
    collection = initialize_collection()
    assert collection is not None

def test_add_and_search():
    """測試新增和搜尋功能"""
    # 清除索引
    clear_index()
    
    # 模擬新增文件
    test_content = "def hello_world(): print('Hello, World!')"
    test_embedding = np.random.rand(1536).astype(np.float32)
    
    add_to_index(test_embedding, test_content, "test.py", "/tmp/test.py")
    
    # 驗證統計
    stats = get_collection_stats()
    assert stats["total_documents"] == 1
    
    # 測試搜尋
    results = search_code("hello world", k=1)
    assert len(results) > 0
    assert "test.py" in results[0]["filename"]
```

## 遷移檢查清單

### 遷移前準備
- [ ] 備份現有 FAISS 索引檔案
- [ ] 確認團隊了解 ChromaDB API
- [ ] 準備測試環境

### 程式碼變更
- [ ] 更新 `requirements.txt`
- [ ] 重寫 `coderag/index.py`
- [ ] 修改 `coderag/search.py`
- [ ] 更新 `coderag/config.py`
- [ ] 修改環境變數檔案

### 測試驗證
- [ ] 執行新的測試套件
- [ ] 驗證搜尋功能正常
- [ ] 檢查效能是否可接受
- [ ] 測試新的進階功能

### 部署準備
- [ ] 更新部署腳本
- [ ] 準備數據遷移腳本
- [ ] 更新監控設定

## 數據遷移腳本

### `scripts/migrate_faiss_to_chromadb.py`
```python
#!/usr/bin/env python3
"""
FAISS 到 ChromaDB 的數據遷移腳本
"""

import os
import sys
import logging
from pathlib import Path

# 新增專案路徑
sys.path.append(str(Path(__file__).parent.parent))

from coderag.config import WATCHED_DIR
from coderag.index import clear_index, add_to_index
from coderag.embeddings import generate_embeddings

def migrate_from_faiss():
    """從 FAISS 遷移數據到 ChromaDB"""
    logging.info("Starting migration from FAISS to ChromaDB...")
    
    # 清除 ChromaDB 索引
    clear_index()
    
    # 重新索引所有檔案
    files_processed = 0
    for root, _, files in os.walk(WATCHED_DIR):
        for file in files:
            if file.endswith(".py"):
                filepath = os.path.join(root, file)
                try:
                    with open(filepath, 'r', encoding='utf-8') as f:
                        content = f.read()
                    
                    embeddings = generate_embeddings(content)
                    if embeddings is not None:
                        add_to_index(embeddings, content, file, filepath)
                        files_processed += 1
                        logging.info(f"Migrated: {filepath}")
                        
                except Exception as e:
                    logging.error(f"Error migrating {filepath}: {e}")
    
    logging.info(f"Migration completed. {files_processed} files processed.")

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    migrate_from_faiss()
```

## 推出策略

### 1. 開發環境先行
- 在開發環境完成遷移
- 充分測試所有功能
- 驗證效能指標

### 2. 分階段推出
- 首先在測試環境部署
- 進行 A/B 測試比較
- 逐步推廣到生產環境

### 3. 回滾計劃
- 保留 FAISS 程式碼分支
- 準備快速回滾機制
- 設定監控告警

## 預期成效

遷移完成後，預期可獲得：

- **程式碼簡化**: 減少 50-60% 的索引相關程式碼
- **維護性提升**: 統一的 API，減少 bug 風險
- **功能增強**: 內建全文搜尋、元資料過濾等新功能
- **開發效率**: 更直觀的 API，加速新功能開發

遷移總時間預估：2-3 個工作日（包含測試和驗證）