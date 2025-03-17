# 주요 원칙
- git branch 전략으로 git-flow를 사용한다.
- 작업을 하기전에 Issue를 작성한다.
- 하나의 Issue를 더 작은 단위인 작업을 나누며, 작업은 Sub Issue로 등록한다.
- Sub Issue를 기준으로 커밋한다.
- Issue를 처리했다면, PR을 작성해 main으로 merge한다.

## git branch 전략
git-flow를 따른다.
> **git-flow**
> * master : 제품으로 출시될 수 있는 브랜치
> * develop : 다음 출시 버전을 개발하는 브랜치
> * feature : 기능을 개발하는 브랜치
> * release : 이번 출시 버전을 준비하는 브랜치
> * hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

브랜치의 이름은 `feature/#이슈번호-내용`의 형식으로 작성한다.

## commit message
Google Commit Convention을 따른다.

> **Google Commit Convention**
> ```<type>(<scope>): <subject>
> <BLANK LINE>
> <body>
> <BLANK LINE>
> <footer>
> ```
> 
> - type(scope): subject 형식이어야 함
> - 허용된 type만 사용 가능 (feat, fix, docs, style, refactor, test, chore)
> - subject는 50자 이내, 소문자로 시작
> - scope는 선택 사항 (괄호 포함)

