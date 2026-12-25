# 읽어 주는 방 — 공유 페이지

게시판 글 등을 복사해 만든 읽기(mp3 + 문장 하이라이트 따라가기)를 URL 하나로 누구나 열 수 있게 게시하는 공개 저장소입니다. GitHub Pages로 서비스됩니다.

- Pages: https://forsys02.github.io/ilgeo-juneun-bang/
- 샘플(템플릿): https://forsys02.github.io/ilgeo-juneun-bang/readings/sample/

## 원칙: 공유 버튼을 눌렀을 때만 게시

- 모든 읽기를 미리 올려 두지 않습니다. **공유 버튼을 눌렀을 때 그 글의 페이지만** 생성해서 이 저장소에 올립니다.
- 공유하지 않은 읽기의 텍스트·mp3는 이 저장소에 들어가지 않습니다.
- `readings/sample/`은 구조 확인용 템플릿 1개만 예외로 둡니다.
- 개인 정보·토큰·계정 정보는 절대 넣지 않습니다. 원본 글의 출처(게시판/작성자/원문 링크)를 페이지에 표기합니다.

## 구조

```
index.html              읽기 목록 (readings.json을 읽어 표시)
readings.json           게시된 읽기 목록 [{slug, title, date}]
readings/
  sample/
    index.html          템플릿 겸 샘플 (플레이어 포함, 데이터만 교체해 복제)
  <slug>/               공유된 읽기 하나
    index.html          sample/index.html 복사본에서 READING 데이터만 교체
    chunk-001.mp3       음성 조각 1
    chunk-002.mp3       음성 조각 2 ...
```

## 새 읽기 추가 방법 (공유 시점에만)

1. `readings/sample/index.html`을 `readings/<slug>/index.html`로 복사합니다. slug는 영문 소문자·숫자·하이픈만 씁니다(예: `20261225-board-post`).
2. 같은 폴더에 mp3 조각을 `chunk-001.mp3`, `chunk-002.mp3` … 순서대로 넣습니다.
3. `index.html` 안의 `READING` 데이터만 교체합니다(아래 형식). `demo`는 지웁니다(false).
4. `readings.json` 맨 앞에 `{"slug": "<slug>", "title": "<제목>", "date": "YYYY-MM-DD"}`를 추가합니다.
5. 커밋·푸시하면 Pages 주소 `https://forsys02.github.io/ilgeo-juneun-bang/readings/<slug>/` 로 열립니다. 이 URL을 게시판 댓글 등에 남깁니다.

공유를 취소하려면 해당 `readings/<slug>/` 폴더와 `readings.json` 항목을 지우고 푸시합니다.

## READING 데이터 형식

```js
const READING = {
  title: "글 제목",
  source: { label: "게시판 이름 · 작성자", url: "원문 링크" },
  chunks: [
    { audio: "chunk-001.mp3", duration: 42.5, sentences: [
      { text: "첫 문장입니다.", keywords: ["핵심 단어"], start: 0, end: 3.2, para: true },
      { text: "둘째 문장입니다.", keywords: [], start: 3.2, end: 6.8 }
    ]}
  ]
};
```

- `chunks[].audio`: 같은 폴더 mp3 파일명. 조각 순서대로 이어 재생됩니다.
- `chunks[].duration`: 조각 길이(초).
- `sentences[].start/end`: 조각 오디오 안 문장 구간(초). 생략하면 `duration`을 글자 수 비율로 나눠 자동 배분합니다.
- `sentences[].keywords`: 굵은 폰트+진한 색으로 칠할 핵심 단어(문장당 1~3개 권장). 본문에 그대로 등장하는 문자열이어야 합니다.
- `sentences[].para`: `true`면 새 문단으로 시작합니다.
- `demo: true`: 오디오 없이 타이머로 진행하는 샘플 확인용. 실제 공유 페이지에서는 제거합니다.

## 플레이어 동작

- 재생 버튼 한 번으로 재생 시작(브라우저 정책상 자동재생 대신 첫 터치 필요), 일시정지/이어 듣기, 다음 문장으로 넘기기 버튼, 속도 0.9~1.5배.
- 현재 문장 하이라이트 + 자동 스크롤로 읽는 부분이 화면 가운데 유지, 읽은 부분 흐려짐.
- 직접 스크롤하면 따라가기가 5초 멈추고 「읽는 곳으로」 버튼으로 복귀.
- 책 느낌 전체화면 텍스트: 15.5px 읽기 편한 산세리프, 자간 좁게(-0.02em), 양쪽 정렬. 핵심 단어는 900 굵기+진한 색.
