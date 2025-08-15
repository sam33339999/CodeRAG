重要說明
==================

這個概念驗證專案在當時是很不錯的。然而現在像 Cursor 和 Windsurf 這樣的工具已經將這個原理內嵌到 IDE 中了。

專案動機
==================

這個專案源於一個簡單的想法：如果可以將整個程式碼庫提供給大型語言模型，而不僅僅是小片段，會如何？
大多數程式設計助手（如 co-pilots）都只在有限的範圍內工作，但我想要一個能夠處理專案完整上下文的工具。

透過將完整的程式碼庫與檢索增強生成（RAG）技術整合，這個概念驗證專案旨在提高程式碼建議的品質和相關性。
目標是了解讓完整程式碼可供即時查詢如何提升生產力。

CodeRAG
=======
CodeRAG 是一個 AI 驱動的程式碼檢索和增強工具，利用 OpenAI 的模型（例如 ``gpt-4`` 或 ``gpt-3.5-turbo``）進行即時程式碼庫查詢、索引和改進。此專案整合了檢索增強生成（RAG）系統，幫助開發者無縫搜索程式碼、獲得建議並實施改進。

功能特性
--------

- **即時程式碼庫索引**：在檔案變更時自動建立索引，並進行即時更新。
- **向量資料庫搜尋**：利用 FAISS 或類似的向量資料庫，使用嵌入向量進行快速高效的程式碼搜尋。
- **對話式程式設計協助**：整合 OpenAI 的 GPT 模型，提供上下文相關的程式碼建議、改進和修復。
- **可配置設定**：使用 ``.env`` 檔案管理特定環境的設定，包括 API 金鑰、模型選擇和目錄。

技術架構
----------

- **OpenAI API**：利用 GPT-4o（或任何其他 OpenAI 模型）進行對話和程式設計改進。
- **Python**：核心功能和 API 互動。
- **FAISS（Facebook AI 相似性搜尋）**：用於基於向量的搜尋。
- **python-dotenv**：管理環境變數。
- **檢索增強生成（RAG）**：結合搜尋和生成模型。

安裝說明
------------------

前置需求
^^^^^^^^^^^^^

- **Python 3.8+**
- **OpenAI API 金鑰**（可在 `這裡 <https://beta.openai.com/signup/>`_ 取得）
- **FAISS**

步驟 1：複製儲存庫
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: bash

   git clone https://github.com/yourusername/CodeRAG.git
   cd CodeRAG

步驟 2：安裝依賴套件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

建立虛擬環境（建議）：

.. code-block:: bash

   python3 -m venv venv
   source venv/bin/activate  # Windows 使用者請用 `venv\Scripts\activate`

安裝必要套件：

.. code-block:: bash

   pip install -r requirements.txt

步驟 3：配置環境變數
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在專案根目錄建立 ``.env`` 檔案並添加以下變數：

.. code-block:: bash

   OPENAI_API_KEY=your_openai_api_key
   OPENAI_EMBEDDING_MODEL=text-embedding-ada-002
   OPENAI_CHAT_MODEL=gpt-4o
   WATCHED_DIR=path_to_your_code_directory
   FAISS_INDEX_FILE=path_to_faiss_index
   EMBEDDING_DIM=1536  # 如果使用不同的嵌入模型請修改此值

步驟 4：執行應用程式
^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. **啟動後端**：

   要啟動後端（索引、嵌入和監控）：

   .. code-block:: bash

      python main.py

2. **啟動前端**：

   要啟動 Streamlit 使用者介面：

   .. code-block:: bash

      streamlit run app.py

使用方式
-----

1. **提出問題**：在介面中輸入您的問題或程式碼請求。模型會搜尋已索引的程式碼庫並提供建議或改進。
2. **檢視建議**：您將收到基於模型分析的合併或修復版本的程式碼。
3. **對話紀錄**：系統會記錄您的查詢和 AI 回應，以便在未來的互動中提供更好的上下文。

專案結構
-----------------

- ``main.py``：執行應用程式的主要腳本。
- ``prompt_flow.py``：處理 OpenAI API 查詢並管理搜尋和對話紀錄。
- ``coderag/config.py``：儲存配置和環境變數。
- ``coderag/search.py``：管理向量資料庫（FAISS）搜尋相關程式碼片段。
- ``.env``：存放特定環境的設定（OpenAI API 金鑰、模型配置等）。
- ``requirements.txt``：列出執行專案所需的 Python 依賴套件。

貢獻指南
------------

歡迎 fork 此儲存庫、開啟議題並提交 pull request。

1. Fork 儲存庫。
2. 建立您的功能分支（``git checkout -b feature/your-feature``）。
3. 提交您的變更（``git commit -am 'Add new feature'``）。
4. 推送到分支（``git push origin feature/your-feature``）。
5. 開啟一個 pull request。

授權條款
-------

此專案採用 Apache 授權條款。詳細資訊請參閱 LICENSE 檔案。