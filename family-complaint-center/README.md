# 우리 집 공식 민원센터

관공서 민원 사이트와 챗봇 UI를 패러디한 가족용 시나리오 인터랙션 페이지입니다.

## 기능

- 민원인·피민원인 별명과 민원 내용을 단계별 챗봇으로 입력
- 접수증, 2~3초 검토 로딩, 랜덤 결과 도장 제공
- 민원 목록과 가족 통계를 브라우저 `localStorage`에 저장
- 외부 서버, 로그인, 결제, 알림 전송 없이 단일 HTML로 실행
- 모바일 우선 반응형 레이아웃

## 로컬 실행

저장소 루트에서 정적 서버를 실행한 뒤 다음 주소를 엽니다.

```bash
python3 -m http.server 8000
```

http://localhost:8000/family-complaint-center/

민원 기록을 초기화하려면 브라우저 개발자 도구에서 `familyCivilComplaints`와 `familyCivilProfile` 키를 삭제하면 됩니다.
