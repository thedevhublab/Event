# Event

가족과 지인을 위한 소규모 이벤트 페이지 모음입니다.

## 배포

이 저장소는 GitHub Pages로 배포됩니다.

- 저장소: https://github.com/thedevhublab/Event
- 페이지 기본 주소: https://thedevhublab.github.io/Event/

## 페이지 목록

| 페이지 | 주소 |
| --- | --- |
| Gift Lotto | https://thedevhublab.github.io/Event/gift/lotto |
| 우리 집 공식 민원센터 | https://thedevhublab.github.io/Event/family-complaint-center |

## 폴더 구조

```text
event/
├── README.md
├── gift/
    └── lotto/
        ├── README.md
        └── index.html
└── family-complaint-center/
    └── index.html
```

## 로컬에서 확인하기

저장소 루트에서 간단한 정적 서버를 실행합니다.

```bash
python3 -m http.server 8000
```

브라우저에서 다음 주소를 엽니다.

```text
http://localhost:8000/gift/lotto/
```
