# 🇫🇷 프랑스어 단어장 · 🇯🇵 일본어 속성 회화

매일 오전 8시 30분, 5단어씩 쌓이는 프랑스어 B1 단어장입니다.
휴대폰 브라우저에서 바로 열어 쓰는 단일 페이지 웹앱입니다.

- 주소: https://ellyylle90.github.io/french-vocab/
- 일본어 페이지: https://ellyylle90.github.io/french-vocab/jp/ (매일 오후 1시 30분, 5개씩)
- 구성: 보라색 헤더 · 요약 카드 · 필터 칩 · 세트 선택 · 단어 카드(발음 듣기 · 예문 3개 · 암기 체크)

## 기능

| 기능 | 설명 |
| --- | --- |
| 🔊 듣기 | 브라우저 음성 합성(Web Speech API, `fr-FR`)으로 단어·예문 발음 |
| 사전 ↗ | Naver 프랑스어사전에서 해당 단어 검색 |
| 필터 | 전체 / 미암기 / B1 어휘 / 실전 회화 (개수 실시간 표시) |
| 암기 체크 | 단어별 토글, `localStorage`에 저장(새로고침해도 유지) |
| 세트 선택 | `data/sets.json`에 세트가 쌓이면 최신 세트가 기본, 이전 세트도 선택 가능 |

## 파일 구조

```
index.html        프랑스어 화면 전체(HTML + CSS + JS, 외부 라이브러리 없음)
data/sets.json    프랑스어 세트·단어 데이터 (매일 갱신되는 파일)
jp/index.html     일본어 화면 전체(같은 구조, 인디고·코랄 테마, ja-JP 발음)
jp/data/sets.json 일본어 세트·항목 데이터 (매일 갱신되는 파일)
```

## 데이터 형식 (`data/sets.json`)

```json
{
  "app": {
    "title": "🇫🇷 프랑스어 단어장",
    "subtitle": "B1 · 실전 회화 · 프랑스어 발음",
    "scheduleNote": "매일 오전 8시 30분 새 세트",
    "dictionary": { "label": "Naver 프랑스어사전 열기", "url": "https://dict.naver.com/frkodict/" }
  },
  "sets": [
    {
      "id": 1,
      "date": "2026-12-01",
      "label": "12/01 (화)",
      "name": "꽁꽁브흐 1번째 세트",
      "words": [
        {
          "fr": "cependant",
          "ipa": "/sə.pɑ̃.dɑ̃/",
          "pos": "접속부사",
          "category": "B1 어휘",
          "meaning": "하지만, 그러나",
          "tip": "선택 사항. 헷갈리기 쉬운 점 한 줄",
          "examples": [
            { "fr": "프랑스어 예문", "ko": "한국어 해석" }
          ]
        }
      ]
    }
  ]
}
```

### 새 세트를 추가할 때

1. `sets` 배열 끝에 새 객체를 넣습니다. `id`는 기존 최대값 + 1.
2. `date`는 `YYYY-MM-DD`, `label`은 화면에 보일 `MM/DD (요일)`, `name`은 `꽁꽁브흐 N번째 세트`.
3. `words`는 5개, 각 단어마다 `examples` 3개(`fr`, `ko`)를 넣습니다.
4. `category`는 정확히 `B1 어휘` 또는 `실전 회화` 중 하나여야 필터 개수가 맞습니다.
5. 이전 세트에 나온 단어는 다시 넣지 않습니다.

## 갱신 방식

`main` 브랜치에 push하면 GitHub Pages가 자동으로 다시 배포합니다(보통 30초~1분).
`data/sets.json`은 캐시를 피하려고 `?v=타임스탬프`로 불러옵니다.

## 일본어 페이지 (`/jp/`)

A1 · 가타카나 & 기본 회화. 프랑스어 페이지와 같은 구조에 일본어 필드만 다릅니다.

- 필터: `전체` / `미암기` / `가타카나` / `핵심 패턴` / `실전 회화`
- 암기 체크는 `localStorage`의 `jp-vocab.memorized.v1` 키에 따로 저장(프랑스어와 섞이지 않음)
- 발음은 Web Speech API `ja-JP`, 사전은 Naver 일본어사전(`https://dict.naver.com/jakodict/`)
- 세트 객체는 `items` 배열을 씁니다(프랑스어의 `words`에 해당). 항목 필드:

```json
{
  "jp": "コーヒー",
  "reading": "こーひー",
  "romaji": "kōhī",
  "pron": "코-히-",
  "pos": "명사 (외래어)",
  "category": "가타카나",
  "meaning": "커피",
  "tip": "한 줄 팁. 「ー」처럼 괄호로 묶은 부분은 굵게 표시됩니다.",
  "examples": [
    { "jp": "コーヒーをください。", "reading": "こーひーをください", "ko": "커피 주세요." }
  ],
  "speech": "선택. 듣기 버튼이 읽을 문장(패턴 항목용)",
  "dictQuery": "선택. 사전 검색어(패턴 항목용)"
}
```

`category`는 `가타카나` · `핵심 패턴` · `실전 회화` 중 하나여야 필터 개수가 맞습니다.
새 세트는 `id`를 기존 최대값 + 1로, `label`은 `MM/DD (요일)`, `name`은 `꽁꽁브흐 N일 차`로 넣습니다.

커밋 작성자는 `ellyylle90 <363409649+ellyylle90@users.noreply.github.com>`를 사용합니다.
GitHub API로 파일을 올릴 때는 `author`/`committer`를 반드시 명시해서 계정 이메일이 공개 이력에 남지 않게 합니다.

## 개인정보

이 저장소에는 개인정보(실명, 연락처, 주소, 이메일 등)를 넣지 않습니다. 단어·예문 데이터만 있습니다.
