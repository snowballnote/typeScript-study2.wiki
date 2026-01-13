```bash
**# 1. GitHub에서 새 레포지토리 만들기**
# 예: https://github.com/your-username/my-new-project

**# 2. 내 로컬 프로젝트 폴더로 이동**
cd ~/workspace/my-new-project  # 본인의 경로에 맞게 수정

# 3. Git 초기화
git init

**# 4. GitHub 원격 저장소 연결**
git remote add origin https://github.com/your-username/my-new-project.git

# 5. 파일 추가 (중요)
# ❌ git add .
# ✅ 실제 프로젝트 폴더만 명시적으로 추가
git add openai0113 react-frontend

**# 6. 첫 커밋**
git commit -m "feat: 초기 프로젝트 설정"
#cf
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

# 7. main 브랜치로 푸시 (기본 브랜치가 main일 경우)
git branch -M main
git push -u origin main

######################
# 커밋메세지 줄나눔
git commit -m "feat: 사용자 등록 기능 추가
- frontend: 회원가입 폼 제작 및 유효성 검사
- backend: 회원가입 API, DB 연동"

# 커밋 메시지 수정
git commit --amend -m "변경할 커밋 메시지"
git push --force