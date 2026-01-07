```bash
**#1 GitHub 레포지토리 클론했는지 확인**
git clone https://github.com/your-username/typeScript-study.git

**#2 커밋 메시지 작성 & 커밋**
git add .

**#3**
git commit -m "feat: _______________"

**#cf**
타입 | 의미

feat | 새로운 기능 추가 (feature)
fix | 버그 수정
docs | 문서 수정 (README, 주석 등)
style | 코드 스타일 변경 (세미콜론, 들여쓰기 등 기능 변화 없음)
refactor | 리팩토링 (기능은 그대로, 코드 구조 개선)
test | 테스트 코드 추가 또는 수정
chore | 빌드, 설정, 패키지 업데이트 등 기타 작업
perf | 성능 개선
ci | CI 관련 설정 변경 (예: GitHub Actions 수정 등)
build | 빌드 관련 파일 수정 (webpack, vite, gradle 등)


**#4 GitHub에 푸시**
git push origin main

######################
# 커밋메세지 줄나눔
git commit -m "feat: 사용자 등록 기능 추가
- frontend: 회원가입 폼 제작 및 유효성 검사
- backend: 회원가입 API, DB 연동"

# 커밋 메시지 수정
git commit --amend -m "변경할 커밋 메시지"
git push --force
