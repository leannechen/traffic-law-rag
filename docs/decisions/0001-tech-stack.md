# ADR 0001：技術選型

狀態：已採用（Step 1）

## 背景

這是一個以「只根據條文回答並標註出處」為目標的 RAG 問答系統，同時是個人專案。需要能快速迭代、型別安全、一鍵啟動。

## 決定與放棄的選項

| 層 | 採用 | 放棄 | 為什麼 |
|---|---|---|---|
| 後端框架 | FastAPI + Pydantic v2 | Flask、Django | 原生支援 async 與 SSE 串流；Pydantic 模型同時是 API schema 與 `LawChunk` 資料契約 |
| Python 工具 | uv、ruff、mypy strict、pytest | pip + venv、black + flake8 | uv 鎖版本且快；ruff 一個工具取代 lint 與 format；strict 型別在處理 LLM 輸出這種鬆散資料時能先擋錯 |
| 向量庫 | Chroma（本機持久化） | pgvector、託管向量庫 | 資料量只有數千條條文，不需要資料庫服務；部署只有一個 Python 程序。代價是無法與關聯資料做 SQL join，規模變大時要遷移（詳見後續 ADR） |
| LLM／Embedding | 介面（`LLMClient`、`Embedder`）後面接 Claude API 與 API 型 embedding | 在程式中直接呼叫 SDK | 評估與測試可換成假實作；之後換模型不動 pipeline |
| 前端 | React 18 + TypeScript + Vite | Next.js | 不需要 SSR；SSE 由瀏覽器直接 `fetch` 串流 |
| 資料請求 | TanStack Query | 手寫 useEffect + fetch | 快取、重試、載入狀態現成 |
| 前端品質 | Biome、tsc strict、Vitest | ESLint + Prettier | 單一工具取代兩個，設定少；Vitest 與 Vite 共用設定 |
| 本機啟動 | Docker Compose | 手動開兩個終端機 | 一行指令起前後端，部署前就驗證容器可跑 |
| CI | GitHub Actions | — | 後端與前端兩個 job 平行，跑 lint、型別、測試 |

## 補充：Embedding 供應商（2026-12-25 補記）

實作使用 Voyage `voyage-4`（`app/core/embedder.py`，Step 3）。**選 Voyage 之前沒有做過模型或供應商比較**：沒有和其他 API 型 embedding 或本機模型跑過同一批題目，當時的選擇理由也沒有留下紀錄。

- 有紀錄的考量只到類型：要支援中文的多語言模型，預設用 API 型以降低部署記憶體，本機模型為替代方案（`docs/archive/implementation-spec.md`）。
- ADR 0004 的 Recall@5 = 1.000、MRR = 0.845 是 `voyage-4` 的 baseline，不能用來說明它比其他模型好。
- 之後若要換模型，實作 `Embedder` 介面、重建索引、重跑評估並與上述 baseline 比較；拒答門檻依相似度分數訂定，也要一併重新評估。

## 後果

- Chroma 與 Biome 的生態都比對手小；遇到冷門問題時資料較少。
- Step 1 的前端容器用 Vite dev server（含 `/api` proxy），方便開發；正式部署的靜態發佈在 Step 12 另行決定。
- 前端使用 React 18，依 spec；Vite 範本預設的 19 已降版。
