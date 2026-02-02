```
import os, requests


API_NAME = "process_json"
HF_TOKEN = os.getenv("HF_TOKEN", None)
base = f"http://10.0.2.11:9002/gradio_api"

auth_h = {"Authorization": f"Bearer {HF_TOKEN}", "Content-Type": "application/json"} if HF_TOKEN else {}
r = requests.post(f"{base}/call/{API_NAME}", headers=auth_h, json={"data": ["查询xx数据"]}, timeout=30)
r.raise_for_status()
eid = r.json()["event_id"]
import json
with requests.get(f"{base}/call/{API_NAME}/{eid}", headers={"Authorization": f"Bearer {HF_TOKEN}", },  timeout=300) as resp:
    a=resp.text.encode('utf-8').decode('unicode_escape').replace("event: complete\n",'').replace('data: ','')
    a=json.loads(a)[0]
    print(a)
    

```
