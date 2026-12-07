# 채널 레이더 — YouTube 채널 실황·영상 분석 웹앱

파일 하나(index.html)로 돌아가는 모바일용 웹앱입니다. 서버가 필요 없습니다.

## 1. API 키 만들기 (무료)
1. https://console.cloud.google.com 에서 프로젝트 생성
2. "API 및 서비스 → 라이브러리"에서 **YouTube Data API v3** 사용 설정
3. "사용자 인증 정보 → API 키 만들기"
4. (권장) 키 제한 → 애플리케이션 제한: **HTTP 리퍼러** 에 호스팅 주소(예: `https://내아이디.github.io/*`) 입력, API 제한: YouTube Data API v3

## 2. 호스팅 (택1)
- **Netlify Drop**: https://app.netlify.com/drop 에 이 폴더를 끌어다 놓기 → 주소 생성
- **GitHub Pages**: 저장소에 파일 올리고 Settings → Pages 켜기

## 3. 폰에서 쓰기
주소 접속 → iPhone: 공유 → "홈 화면에 추가" / Android: 메뉴 → "홈 화면에 추가"
설정에서 API 키 입력 → 채널(@핸들 / URL / UC… ID) 추가 → '샘플 데이터' 체크 해제

## 할당량
첫 로딩은 기간에 따라 채널당 수~수십 유닛(50개당 약 3유닛), 이후 5분 자동 갱신은 채널당 약 3유닛만 씁니다 (일일 무료 10,000 유닛).
비싼 search API(100유닛)는 쓰지 않고, 업로드 목록 + 영상 상세로 라이브 여부를 판단합니다.
