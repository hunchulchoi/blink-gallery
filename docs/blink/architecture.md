# 구조·검색 설계

G7 upstream dbe88420c3219f42db1ac16a7e6bb17a438e144d. 기존 sirsoft-board API 재사용. 전용 사용자 템플릿 및 Scout OpenSearch 플러그인. MariaDB와 OpenSearch는 기존 .env 설정 사용. DB 큐 워커로 커밋 이후 최신 상태 동기화. Nori 분석, 제목 우선 검색, 권한 검증, 버전 인덱스/별칭 재색인. 인증정보는 문서·이슈·소스에 기록하지 않는다.
