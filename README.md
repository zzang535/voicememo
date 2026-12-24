<div align="center">

# Saynote (voicememo)

**話すだけで書けるメモ。音声をテキスト化し、AIが要約と感情を整理するWebアプリ**<br>
A voice memo web app that transcribes your speech and lets AI summarize it and tag your emotions<br>
말하면 적히는 메모. 음성을 글로 바꾸고 AI가 요약과 감정을 정리하는 웹 앱

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Speech--to--Text-4285F4?logo=googlecloud&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)

[Live: saynote.singingbird.org](https://saynote.singingbird.org)

[日本語](#日本語) · [English](#english) · [한국어](#한국어)

</div>

---

## 日本語

### 概要

Saynote は、1分ほど話すだけでメモが残る音声メモサービスです。録音した音声をテキストに変換し、AIが一行タイトル・感情タグ・その根拠を付けます。感情タグは認知行動療法(CBT)の「自動思考」に基づく語彙に限定しており、日々の気持ちを同じ物差しで振り返れます。

- **期間**: 2025年9月 ～ 2026年4月
- **担当**: 個人開発。企画・UIデザイン・フロントエンド・API・インフラ
- **リポジトリ**: Webアプリ(本リポジトリ)・モバイルアプリ [voicememo-app](https://github.com/zzang535/voicememo-app)

### 主な機能

| 機能 | 内容 |
|---|---|
| 音声録音 | ブラウザのマイクで録音、録音時間の上限をポリシーで管理 |
| 音声認識 | Google Cloud Speech-to-Text(韓国語・句読点自動付与) |
| AI分析 | 一行タイトル・感情タグ(2～4個)・感情の根拠を自動生成 |
| メモ管理 | メモ一覧・詳細・編集、編集後の再分析 |
| ログイン不要 | 初回アクセス時に匿名ID(例: `dragon-0001`)を発行 |
| 運用 | メンテナンスモード、バージョン履歴API、利用規約・プライバシーポリシー |

### 技術的なポイント

**1. iOS Safari を含むブラウザ間の録音互換性**<br>
`MediaRecorder` が対応するMIMEタイプを `audio/webm;codecs=opus` → `audio/webm` → `audio/mp4` の順に確認して選び、iOS Safari でも同じ流れで録音できるようにしました。

**2. 同期APIの60秒制限を越える音声認識**<br>
Speech-to-Text の同期認識は約60秒が上限です。音声を Google Cloud Storage にアップロードしてから `LongRunningRecognize`(`latest_long` モデル)で処理する方式を用意し、`recordingPolicy` 一か所で同期方式と切り替えられるようにしました。

**3. 結果がぶれないAI感情分析**<br>
OpenAI `gpt-4o-mini` を JSON モードで呼び出し、出力を `summary`・`emotions`・`reasoning` に固定しました。感情語はCBTの自動思考データから抽出した許可リストの中だけで選ばせ、メモ間でタグを比較できるようにしています。プロンプトは V1～V4 としてバージョン管理しました。

**4. ログインなしで使える匿名ID**<br>
連番テーブルから未使用の最小番号を取り出し、十二支の動物名と組み合わせて `dragon-0001` のようなIDを発行します。会員登録の手間をなくしつつ、メモをユーザーごとに保存できます。

### 技術スタック

| 領域 | スタック |
|---|---|
| フロントエンド | Next.js 16(App Router)・React 19・TypeScript・Tailwind CSS 4 |
| API | Next.js Route Handlers |
| 音声・AI | Google Cloud Speech-to-Text・Google Cloud Storage・OpenAI API(gpt-4o-mini) |
| データベース | MySQL(mysql2) |
| インフラ | Docker・GitHub Actions(セルフホストランナー)・GitHub Container Registry |

### アーキテクチャ

```mermaid
flowchart LR
  U[Browser<br>or voicememo-app] -->|audio| N[Next.js<br>Route Handlers]
  N -->|upload| G[(Cloud Storage)]
  G --> S[Speech-to-Text<br>LongRunningRecognize]
  S -->|text| N
  N -->|text| O[OpenAI<br>gpt-4o-mini]
  O -->|summary, emotions| N
  N --> D[(MySQL)]
```

### ローカル実行

```bash
npm install
# .env.local: DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_DATABASE,
#             GOOGLE_APPLICATION_CREDENTIALS_JSON, GCS_BUCKET_NAME, OPENAI_API_KEY
npm run dev
```

---

## English

### Overview

Saynote is a voice memo service: talk for about a minute and the memo is saved. The recording is converted to text, and AI adds a one-line title, emotion tags and the reasoning behind them. Emotion tags are limited to a vocabulary based on the "automatic thoughts" of cognitive behavioral therapy (CBT), so daily feelings can be looked back on with the same yardstick.

- **Period**: September 2025 – April 2026
- **Role**: Personal project. Planning, UI design, frontend, API and infrastructure
- **Repositories**: Web app (this repo) · Mobile app [voicememo-app](https://github.com/zzang535/voicememo-app)

### Key Features

| Feature | Description |
|---|---|
| Voice recording | Record with the browser microphone, with a recording time limit set by policy |
| Speech recognition | Google Cloud Speech-to-Text (Korean, automatic punctuation) |
| AI analysis | Generates a one-line title, 2–4 emotion tags and the reasoning |
| Memo management | List, detail and edit views, re-analysis after editing |
| No sign-up | An anonymous ID (e.g. `dragon-0001`) is issued on the first visit |
| Operations | Maintenance mode, version history API, terms of service and privacy policy |

### Technical Highlights

**1. Recording that works across browsers, including iOS Safari**<br>
The app checks which MIME type `MediaRecorder` supports in the order `audio/webm;codecs=opus` → `audio/webm` → `audio/mp4`, so iOS Safari records through the same flow as other browsers.

**2. Speech recognition beyond the 60-second sync limit**<br>
Synchronous Speech-to-Text recognition is capped at about 60 seconds. Audio can be uploaded to Google Cloud Storage first and processed with `LongRunningRecognize` (`latest_long` model), and a single `recordingPolicy` setting switches between the two modes.

**3. AI emotion analysis with consistent output**<br>
OpenAI `gpt-4o-mini` is called in JSON mode and the output is fixed to `summary`, `emotions` and `reasoning`. Emotion words must come from an allow-list extracted from the CBT automatic-thought data, so tags stay comparable across memos. Prompts are versioned from V1 to V4.

**4. Anonymous IDs instead of sign-up**<br>
The API takes the smallest unused number from a sequence table and combines it with a Chinese zodiac animal to issue IDs like `dragon-0001`. Users skip registration, and memos are still stored per user.

### Tech Stack

| Area | Stack |
|---|---|
| Frontend | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 |
| API | Next.js Route Handlers |
| Speech · AI | Google Cloud Speech-to-Text · Google Cloud Storage · OpenAI API (gpt-4o-mini) |
| Database | MySQL (mysql2) |
| Infra | Docker · GitHub Actions (self-hosted runner) · GitHub Container Registry |

### Architecture

```mermaid
flowchart LR
  U[Browser<br>or voicememo-app] -->|audio| N[Next.js<br>Route Handlers]
  N -->|upload| G[(Cloud Storage)]
  G --> S[Speech-to-Text<br>LongRunningRecognize]
  S -->|text| N
  N -->|text| O[OpenAI<br>gpt-4o-mini]
  O -->|summary, emotions| N
  N --> D[(MySQL)]
```

### Getting Started

```bash
npm install
# .env.local: DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_DATABASE,
#             GOOGLE_APPLICATION_CREDENTIALS_JSON, GCS_BUCKET_NAME, OPENAI_API_KEY
npm run dev
```

---

## 한국어

### 개요

Saynote(세이노트)는 1분쯤 말하면 메모가 남는 음성 메모 서비스입니다. 녹음한 음성을 글로 바꾸고, AI가 한 줄 제목 · 감정 태그 · 그 근거를 붙입니다. 감정 태그는 인지행동치료(CBT)의 「자동적 사고」에 바탕을 둔 단어로만 고르게 해서, 매일의 기분을 같은 기준으로 돌아볼 수 있습니다.

- **기간**: 2025년 9월 ~ 2026년 4월
- **역할**: 개인 프로젝트. 기획 · UI 디자인 · 프런트엔드 · API · 인프라
- **저장소**: 웹 앱(이 저장소) · 모바일 앱 [voicememo-app](https://github.com/zzang535/voicememo-app)

### 주요 기능

| 기능 | 내용 |
|---|---|
| 음성 녹음 | 브라우저 마이크로 녹음, 녹음 시간 상한을 정책으로 관리 |
| 음성 인식 | Google Cloud Speech-to-Text (한국어, 문장부호 자동) |
| AI 분석 | 한 줄 제목 · 감정 태그(2~4개) · 감정 근거 자동 생성 |
| 메모 관리 | 메모 목록 · 상세 · 수정, 수정 뒤 다시 분석 |
| 로그인 없음 | 처음 들어올 때 익명 ID(예: `dragon-0001`) 발급 |
| 운영 | 점검 모드, 버전 이력 API, 이용약관 · 개인정보 처리방침 |

### 기술 포인트

**1. iOS Safari까지 되는 브라우저 녹음 호환**<br>
`MediaRecorder`가 지원하는 MIME 타입을 `audio/webm;codecs=opus` → `audio/webm` → `audio/mp4` 순서로 확인해 골라, iOS Safari에서도 같은 흐름으로 녹음되게 했습니다.

**2. 동기 API의 60초 제한을 넘는 음성 인식**<br>
Speech-to-Text 동기 인식은 약 60초가 상한입니다. 음성을 Google Cloud Storage에 먼저 올리고 `LongRunningRecognize`(`latest_long` 모델)로 처리하는 방식을 만들고, `recordingPolicy` 한 곳에서 동기 방식과 바꿀 수 있게 했습니다.

**3. 결과가 흔들리지 않는 AI 감정 분석**<br>
OpenAI `gpt-4o-mini`를 JSON 모드로 호출하고 출력을 `summary` · `emotions` · `reasoning`으로 고정했습니다. 감정 단어는 CBT 자동적 사고 데이터에서 뽑은 허용 목록 안에서만 고르게 해, 메모끼리 태그를 비교할 수 있습니다. 프롬프트는 V1 ~ V4로 버전을 나눠 관리했습니다.

**4. 가입 없이 쓰는 익명 ID**<br>
순번 테이블에서 아직 안 쓴 가장 작은 번호를 꺼내 12간지 동물 이름과 붙여 `dragon-0001` 같은 ID를 발급합니다. 가입 절차 없이도 메모를 사용자별로 저장할 수 있습니다.

### 기술 스택

| 영역 | 스택 |
|---|---|
| 프런트엔드 | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 |
| API | Next.js Route Handlers |
| 음성 · AI | Google Cloud Speech-to-Text · Google Cloud Storage · OpenAI API (gpt-4o-mini) |
| 데이터베이스 | MySQL (mysql2) |
| 인프라 | Docker · GitHub Actions (셀프 호스티드 러너) · GitHub Container Registry |

### 구성도

```mermaid
flowchart LR
  U[Browser<br>or voicememo-app] -->|audio| N[Next.js<br>Route Handlers]
  N -->|upload| G[(Cloud Storage)]
  G --> S[Speech-to-Text<br>LongRunningRecognize]
  S -->|text| N
  N -->|text| O[OpenAI<br>gpt-4o-mini]
  O -->|summary, emotions| N
  N --> D[(MySQL)]
```

### 로컬 실행

```bash
npm install
# .env.local: DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD, DB_DATABASE,
#             GOOGLE_APPLICATION_CREDENTIALS_JSON, GCS_BUCKET_NAME, OPENAI_API_KEY
npm run dev
```
