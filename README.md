<img width="1566" height="520" alt="image" src="https://github.com/user-attachments/assets/0e82108a-badf-4013-9410-cb3b06c83a88" />

# n8n Automation Workflows

## 회의록 자동화 파이프라인
Google Drive에 오디오 파일 업로드 시 자동으로 Notion 회의록 생성

### 기술 스택
- n8n (셀프호스팅 / GCP VM)
- Google Drive API
- OpenAI Whisper API
- GPT-4o
- Notion API

### 워크플로우 흐름
Google Drive Trigger → Download File → Whisper STT → GPT 요약 → Notion 저장
