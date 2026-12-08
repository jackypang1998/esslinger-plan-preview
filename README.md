# Esslinger 定锚批预览宿主

静态预览页 + 反馈 API（仅 Python 3 标准库）。

## 公网地址（当前）

- **主入口（GitHub Pages，可读可批）**: https://jackypang1998.github.io/esslinger-plan-preview/  
- 用户只打开上面这个地址即可批注；隧道地址会轮换，对用户透明。
- **反馈 API 隧道（当前 API_BASE / Pinggy）**: https://zlput-2a09-bac1-19a0--77-53.run.pinggy-free.link
- 备用 Serveo: https://af9785cdfa031ab9-122-231-199-39.serveousercontent.com（corkscrew 已起；POST 通，GET/OPTIONS 常 502，未作 API_BASE）
- 备用 localhost.run: https://bd35dd1d7da4a5.app.lhr.life（POST/OPTIONS 通，GET 偏慢）
- 备用 Pinggy free: https://yzmxo-2a09-bac1-19a0--77-53.free.pinggy.net


## 启动



其他备选（本沙箱常失败）：cloudflared（edge 7844/530）、localtunnel（502）。

## API

- GET /api/feedback → 全部已存反馈 JSON
- POST /api/feedback body: JSON
  - 覆盖写入 / 追加
  - CORS

## 整盘操盘如何读反馈

- 最新：data/latest.json
- 历史：data/submissions/
- 隧道挂时：用户从 Pages 复制 Markdown / Issue / 聊天粘贴
