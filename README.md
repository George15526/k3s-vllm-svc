# k3s-vllm-svc

## 部署過程

### 流程
1. 跳轉至專案資料夾\
`cd k3s-vllm-svc`

2. 應用此設定檔 (`vllm-qwen.yml`)\
`kubectl apply -f vllm-qwen.yaml`

3. 查看 pod 狀況
- `kubectl -n llm get pods -o wide`
- `kubectl -n llm get svc`

4. 設定 k3s 內部轉發 port (8000:8000)\
`kubectl -n llm port-forward pod/<pod_name> 8000:8000`

5. 確認是否能夠成功使用\
`curl http://127.0.0.1:8000/v1/models`

6. 可能得到的回應：
    ```json=
    {
        "object": "list",
        "data": [
            {
                "id": "Qwen/Qwen2.5-3B-Instruct",
                "object": "model",
                "created": 1773025099,
                "owned_by": "vllm",
                "root": "Qwen/Qwen2.5-3B-Instruct",
                "parent": null,
                "max_model_len": 4096,
                "permission": [
                    {
                        "id": "modelperm-9a2e7a70001d41f98830b9b9b376cbdd",
                        "object": "model_permission",
                        "created": 1773025099,
                        "allow_create_engine": false,
                        "allow_sampling": true,
                        "allow_logprobs": true,
                        "allow_search_indices": false,
                        "allow_view": true,
                        "allow_fine_tuning": false,
                        "organization": "*",
                        "group": null,
                        "is_blocking": false
                    }
                ]
            }
        ]
    }
    ```

### 問題解決
1. Kubernetes Service 名稱與 vllm 撞名，環境變數會與自動注入的 `VLLM_*` 造成衝突
- 解法：修改或自定義 Service 名稱，即可成功啟動

2. Image 未拉取成功
- 解法：
    - 查看目前名稱與 vllm 相關的 image：\
     `sudo k3s crictl images | grep vllm`

    - 或者手動拉取 image：\
     `sudo crictl pull docker.io/vllm/vllm-openai:v0.7.3`