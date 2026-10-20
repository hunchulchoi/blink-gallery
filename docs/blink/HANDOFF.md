# Blink Gallery 개발 서버 이전 인계

기록: 2026-10-20 (Asia/Seoul). 사용자 요청으로 추가 구현을 멈추고 이전 준비 상태를 기록함.

## 현재 상태

- 기능 구현 전 기반 소스 도입 단계. 갤러리 전용 템플릿과 OpenSearch 플러그인은 아직 작성하지 않음.
- G7 원본: https://github.com/gnuboard/g7
- 기준 커밋: dbe88420c3219f42db1ac16a7e6bb17a438e144d (README 표기 7.1.0).
- 소스는 tarball로 현재 저장소 루트에 복사. 기존 origin은 변경하지 않음.
- origin: ssh://git@forgejo.dgst.me:2222/choihunchul/blink-gallery.git
- 현재 main에는 커밋이 전혀 없음. 가져온 소스와 문서는 모두 미추적이며 커밋/푸시하지 않았음. 새 서버에서 git clone만 하면 현재 작업을 받을 수 없음.
- 기존 .env와 .env.example 보존. G7 기본 환경 예제는 .env.g7.example에 별도 보관.
- .gitignore는 G7 기본 규칙에 로컬 환경 제외를 추가. .env와 node_modules는 제외 확인. vendor/는 G7의 .gitkeep 등 때문에 git status에 표시되므로 전체 add 전 내용 확인 필요.
- composer install 성공 (lock 기준 dev 포함, package:discover 성공).
- npm ci 성공 (255 packages). npm 12가 esbuild/fsevents 설치 스크립트를 차단했다고 알림. 실제 프런트엔드 빌드는 아직 실행하지 않음.
- 테스트, 브라우저 화면 검증, G7 설치, 마이그레이션, DB/OpenSearch 연결 검증은 수행하지 않음.
- 앱 서버나 큐 워커는 시작하지 않음. 원격 DB 및 OpenSearch 인덱스 변경 없음.

## 확정된 요구사항

- 관리자 등록 전용 작품/제품/시공 사례 갤러리.
- 밝고 미니멀한 화면, PC 3열/모바일 2열, 4:3 썸네일, 제목/카테고리/댓글 수/좋아요 수.
- 여러 장 업로드, 대표 이미지 선택, 이미지 순서 변경, 상세 및 확대 보기.
- 회원/비회원 댓글 허용. 비회원은 비밀번호 검증, 요청 제한과 허니팟으로 스팸 방지.
- 회원만 게시글 좋아요/취소. G7 like 반응 재사용하며 중복 방지 및 본인 글 제한은 기존 정책 유지.
- OpenSearch + Nori: 제목/본문/카테고리 검색, 제목 가중치, 댓글 검색 제외.
- 게시글 변경은 커밋 이후 DB 큐로 최신 상태 동기화. 재시도와 명시적 일괄 재색인 제공.
- 검색 결과는 DB 현재 공개 상태/읽기 권한 검증. 비밀글/비공개/삭제글 노출 금지.
- 검색 장애 때 다른 기능은 유지하고 검색 재시도 안내.
- Redis 추가 없이 DB 큐 사용. 서버 배포는 아직 범위에 포함하지 않음.

## 기존 인프라와 환경 설정

사용자가 .env에 stage.devfor.link의 MariaDB/OpenSearch 접속정보를 제공함. 비밀 값은 이 문서에 포함하지 않음.

존재하는 키:
- DB_CLIENT, DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, DATABASE_URL
- MARIADB_HOST, MARIADB_PORT, MARIADB_DATABASE, MARIADB_USER, MARIADB_PASSWORD
- OPENSEARCH_HOST, OPENSEARCH_PORT, OPENSEARCH_URL, OPENSEARCH_INDEX, OPENSEARCH_ANALYZER

주의: 아직 Laravel 키 매핑을 구현하지 않음. G7 기본 mysql 연결은 DB_WRITE_* / DB_READ_*를 쓰며, mariadb 연결은 DB_DATABASE / DB_USERNAME 등을 쓰므로 기존 .env만으로 올바르게 연결된다고 가정하지 말 것. G7 설치용 APP_KEY 등도 확인 필요.

계획: MARIADB_*를 Laravel 설정에 연결하고, OPENSEARCH_URL 우선/HOST·PORT 보조 설정을 제공. 기존 인덱스와 분석기/Nori 호환성을 먼저 읽기 전용으로 확인하고, 필요하면 갤러리 전용 버전 인덱스와 별칭 전환 구현. 공유 인덱스 덮어쓰기 금지.

## Plane

- 프로젝트: Blink Gallery (하이픈 이름은 API에서 거절됨), 식별자 BLINK.
- URL: https://plane.devfor.link/zodiac/projects/392804f4-3c29-4031-beb6-a001f500d63c/issues/
- Project ID: 392804f4-3c29-4031-beb6-a001f500d63c
- Page 4개 생성: 요구사항·완료 기준 / 구조·검색 설계 / 실행·운영 가이드 / 진행 현황·결정 기록.
- Issue BLINK-1~15 생성 완료. 이름과 ID는 plane.json 참조. 완료로 처리한 Issue 없음.
- Module은 실제로 0개: 프로젝트의 Modules 기능이 꺼져 있어 생성 요청이 HTTP 400으로 거절됨. plane.json의 5개 module 값은 null이다.
- Public 전환도 미완료: 생성 시 network=2 (Private), module_view=false, issue_views_view=false, is_deployed=false.
- Public/Modules/Issues 뷰 설정은 공개 API/CLI에서 지원하지 않으므로 로그인된 UI 필요.
- Aside 세션 eJvgC4qf97Z2dk91은 로그인 화면에서 차단됨. 저장 로그인 없음. 사용자에게 Aside에서 로그인 후 알려달라고 요청한 상태.
- 로그인 후 BLINK만 워크스페이스 Public으로 설정하고 Modules/Issues 뷰 활성화, 5개 모듈 생성 및 기존 이슈 연결. 인터넷 Deploy는 하지 않음.
- 이슈/문서에 비밀 값 기록하지 말 것. Page의 렌더링은 아직 시각 검증하지 않음.

### Module별 이슈 연결 예정

| Module | Issue |
|---|---|
| 기반 구성 | BLINK-1 기준 커밋 도입, 2 연결 검증, 3 앱·워커 실행 |
| 갤러리 | BLINK-4 관리자·이미지, 5 목록·카테고리, 6 상세·확대 |
| 댓글·좋아요 | BLINK-7 댓글·스팸 방지, 8 좋아요·취소 |
| 한국어 검색 | BLINK-9 Scout 플러그인, 10 Nori·매핑, 11 UI·권한, 12 동기화·재색인 |
| 검증·운영 | BLINK-13 통합 테스트, 14 모바일 검증, 15 운영 문서 |

## 조사한 G7 확장 지점

- Laravel 12 / React 19 / Vite / Tailwind 4 / Laravel Scout.
- sirsoft-board 모듈에 gallery 유형, 비회원 댓글, 게시글/댓글 reaction과 첨부 기능이 있음.
- 방문자 화면은 모듈이 아니라 사용자 템플릿이 소유. sirsoft-basic을 참고해 blink-gallery 템플릿 추가 예정이며 아직 복사/수정하지 않음.
- 템플릿의 gallery/index partial에 기존 이미지 오버레이 카드가 있어 밝은 카드로 변경 필요. 상세는 기본 partial을 재사용함. lightbox 의존성 존재하나 실제 화면 동작은 미검증.
- 검색 드라이버 등록: core.search.engine_drivers 필터 훅.
- 검색 점검 확장: core.search.index_maintainers 필터 훅 및 SearchIndexMaintainer 계약.
- 중요: Scout Engine만 구현하면 목록 검색에 적용되지 않음. App\Search\Contracts\KeywordPredicateProvider도 구현해야 하며 미구현 시 LIKE 폴백.
- KeywordSearchContext.keyCap을 지켜 ID 집합이 무제한으로 커지지 않도록 해야 함.
- Post는 Searchable trait를 쓰지만 toSearchableArray에는 title/content만 있어 플러그인에서 안전한 색인 투영 추가 필요.
- Post.shouldBeSearchable()은 현재 외부 드라이버이면 true이므로 공개/비밀/삭제 상태를 추가 검증해야 함.
- PostRepository 공개 검색은 published/is_secret=false를 DB에서 검증함. 이 경계를 우회하지 말 것.
- 훅 sirsoft-board.search.post.index_should_update가 있음.
- 모든 확장은 _bundled에서 개발하고 artisan install/update 명령으로 활성본에 반영.
- 원본 개발 규칙은 UPSTREAM_AGENTS.md 및 docs/extension 문서 참조.

## 다음 서버에서 재개 순서

1. 현재 작업 폴더 전체를 복사하거나, 검토 후 커밋/푸시해서 옮긴다. .env는 별도 안전한 경로로 이전한다. 현재 원격만으로 복원 불가.
2. Linux로 옮길 때 node_modules/vendor는 재사용하지 말고 잠금 파일로 composer install 및 npm ci 재설치. .env.g7.example과 실제 키 매핑을 확인한다.
3. Plane CLI 설정과 인증은 이 저장소에 없음. 새 서버에 별도로 구성한다. 로컬 설정 경로는 ~/.config/plane/env이며 토큰을 문서/저장소에 복사하지 않는다.
4. Plane UI 로그인 후 Public/Modules/Issues 뷰를 설정하고 기존 Issue를 모듈에 연결한다.
5. 기존 MariaDB와 OpenSearch를 읽기 전용으로 점검한 뒤 앱 설치와 환경 매핑부터 진행한다.
6. 갤러리 템플릿 및 검색 플러그인 구현, 변경 범위 테스트, 모바일 검증 후 Plane 완료 상태 반영.

/tmp의 tarball, 추출 디렉토리, Plane 임시 생성 스크립트는 인계에 필요하지 않다. 소스와 docs/blink/plane.json에 필요한 결과가 남아 있다.
