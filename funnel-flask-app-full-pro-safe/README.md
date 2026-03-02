# Funnel Flask App (Full Pro SAFE)

- UI（計算フォーム）
- CSV出力
- PDF出力（NotoがあればNoto、無ければ自動フォールバック）
- ロゴ挿入（static/logo.png を置換）
- Render/Gunicorn対応（wsgi.py）

## Render
Build: pip install -r requirements.txt
Start: gunicorn wsgi:app
