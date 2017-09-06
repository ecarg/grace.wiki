## GitHub
* 깃헙을 이용해 소스 코드 및 공동 작업을 합니다. (뭘 당연한 것을..)
* git-flow
  - 브랜치/머지 전략은 [git-flow](https://danielkummer.github.io/git-flow-cheatsheet/index.ko_KR.html)를 사용합니다.
  - "git flow" 명령을 위해 git 플러그인을 설치합니다.

## Issue Tracker
* 깃헙에 내장된 이슈 트래커를 사용하여 이슈를 관리합니다.
* 작업(코드 수정)을 진행하는 절차
  - 이슈를 등록하고 담당자(개발하는 사람)를 할당합니다. (이슈 번호: 3)
  - develop으로부터 feature/3 브랜치를 생성합니다.
  - 커밋 로그에는 반드시 이슈 번호를 명시합니다. (예: "이 코드는 내가 봐도 멋진 것 같아. #3")
  - feature/3 브랜치에 작업을 마치고 브랜치를 origin에 push 합니다.
  - develop <-> feature/3간의 pull request를 만들어 담당자, 리뷰어를 설정합니다.
  - 풀리퀘 담당자는 feature/3 브랜치를 모든 리뷰어의 리뷰 후 문제가 없으면 develop 브랜치에 머지합니다.
  - 풀리퀘 담당자는 feature/3 브랜치를 삭제하고 3번 이슈를 닫습니다.

## PEP8
* Python 버전은 3.6으로 맞추고 [PEP8](https://www.python.org/dev/peps/pep-0008/)을 준수합니다.
* [Pylint](https://www.pylint.org/)를 이용해 수정한 코드는 커밋 전에 반드시 검사합니다.
* [git-pylint-commit-hook](http://git-pylint-commit-hook.readthedocs.io/en/latest/)을 설치하고 커밋 훅을 설정합니다.