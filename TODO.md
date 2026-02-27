# 待办事项

## 1. [紧急] 清理 Next.js Turbopack 缓存

**问题**: VoiceChat.tsx 源码已改为 `/api/v1/health`，但 Turbopack 缓存（`.next/dev/cache/turbopack/`）中仍保留旧的 `/api/health` 路径，导致浏览器请求 404，VoiceChat 显示"后端服务异常"。

**解决方案**:
1. 停止前端 dev server
2. 删除 `.next` 目录：`rm -rf frontend/.next`
3. 重启：`cd frontend && npm run dev`
4. 浏览器硬刷新 Ctrl+Shift+R

**验证**: 浏览器控制台不再出现 `GET http://localhost:8000/api/health 404`，VoiceChat 显示"点击按钮开始录音"

---

## 2. 测试语音对话完整流程

**背景**: 语音模块已从独立服务（`语音模块/`）集成到主后端。

**已完成**:
- 后端 dialog 路由注册成功（POST /api/v1/dialog/audio 返回 422 说明路由存在）
- health 检查端点正常（/api/v1/health 返回 200）
- 前端 VoiceChat.tsx API 路径已更新
- `npm run build` 前端编译无错误

**待测试**:
1. 前端录音 → 上传 WAV → 后端处理
2. 后端连接豆包 WebSocket API（wss://openspeech.bytedance.com）
3. 接收 PCM 音频响应 → 前端播放
4. 豆包 API 密钥是否有效（APP_ID=7399817123）

**相关文件**:
- `backend/app/services/voice/` — 语音服务包
- `backend/app/api/v1/endpoints/dialog.py` — 路由
- `frontend/src/components/VoiceChat.tsx` — 前端组件

---

## 3. 提交所有未 commit 的更改到 Git

当前分支: `feature/new`

**语音模块集成（新建文件）**:
- `backend/app/services/voice/__init__.py`
- `backend/app/services/voice/protocol.py`
- `backend/app/services/voice/config.py`
- `backend/app/services/voice/client.py`
- `backend/app/services/voice/session.py`
- `backend/app/api/v1/endpoints/dialog.py`

**语音模块集成（修改文件）**:
- `backend/app/api/v1/router.py` — 添加 dialog router
- `backend/app/config.py` — 添加 VOICE_* 环境变量
- `backend/.env` — 添加豆包 API 密钥
- `backend/requirements.txt` — 移除 pyaudio
- `frontend/src/components/VoiceChat.tsx` — API 路径 /api/ → /api/v1/

**之前的 TypeScript 修复**:
- `frontend/src/components/ImageGenerator.tsx` (line 210)
- `frontend/src/components/VisualizationGenerator.tsx` (line 216)

---

## 4. 缺失的 API 密钥和服务

**缺失配置**:
- `AUDD_API_KEY` — 音频识别 API（AudD），未配置
- `OPENAI_IMAGE_API_KEY` / `GOOGLE_IMAGE_API_KEY` — 图片生成 API，未配置
- Redis 未安装 — Celery 图片生成任务需要 Redis

**已配置但未测试**:
- `AI_API_KEY` (奶龙api) — 用于 AI 聊天
- 豆包 Realtime API — APP_ID=7399817123 用于语音对话

**影响**:
- 音频分析生图功能不可用（缺 Redis + 图片 API 密钥）
- AudD 音频识别不可用
- AI 聊天和语音对话功能需要实际测试确认
