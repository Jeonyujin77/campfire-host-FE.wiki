# Issue
* 발행 기준: 분업된 작업 단위
* 이슈 내용: 작업 단위가 완료되기 위해 구현해야할 내용을 간략하게 구현상세로 작성

# Branch
## 공통 Branch
```
main: 실제 배포 브랜치
dev: 개발용 브랜치
```

## 개별 Branch
* 생성 기준: 발행한 이슈 단위
* 브랜치 명 네이밍 규칙: 축약어, 고유명사인 경우를 제외하고 소문자로 작성

**페이지 브랜치명 작성 예시**
> 기본 구조<br/><br/>
> feat/[기능]<br/><br/>
> 작성 예시<br/><br/>
> feat/signupPageView

## Commit Convention
**커밋 메세지 작성 예시**
> 기본 구조<br/><br/>
> [작업 타입] : [발행한 이슈 번호] [작업 내용]<br/><br/>
> 작성 예시<br/><br/>
> FEAT: #1 add main page view<br/><br/>
> FIX: #1 modify main page list style

### 작업 타입
```
FEAT: 새로운 기능의 추가
FIX: 버그 수정
DOCS: 문서 수정
STYLE: 스타일 관련 기능(코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
REFACTOR: 코드 리펙토링
TEST: 테스트 코트, 리펙토링 테스트 코드 추가
CHORE: 빌드 업무 수정, 패키지 매니저 수정(ex .gitignore 수정 같은 경우)
```

### 작업 내용
```
add [추가된 기능]: 기능 추가 (ex. add search bar)
modify [개선된 기능]: 기능 개선
fix [수정된 기능]: 기능 버그 수정
delete [삭제된 기능]: 기능 삭제
```


