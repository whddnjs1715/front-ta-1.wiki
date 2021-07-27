## ✨ Issue
구현하고자 하는 기능 단위로 issue를 발행한다.


-----

## ✨ Branch

### 브랜치 생성 규칙

기능단위로 브랜치를 생성한다. <br>
브랜치명은 아래와 같은 규칙을 따른다.<br>
<br>


### 브랜치 계층 구조

master > develop > feat/MainPageUI <br>
* feature 브랜치에서 개발 후 develop 브랜치로 Pull Request를 통해 merge 한다.
* 직접 develop 브랜치에 push하지 않는다.

-----------

## ✨ Pull Request

- 개별 기능구현이 완성이 되면, `develop`브랜치로 Pull Request를 요청하여 merge요청을 한다. <br>
- Pull Request 를 merge하기 전에는 서로 notify 한다. <br>
- 매 작업 전에는 develop 브랜치를 pull해서 최신 상태를 로컬로 가져오는 과정을 거친다. <br>

---------

## ✨ Commit Message Convention

| **Usage**  | **Commit Type** |
|:---------------:|:---------:|
|이니셜 커밋|init:|
|새로운 기능 구현|feat:|
|버그 해결, 잘못된 코드 변경|fix:|
|코드 리팩토링|refactor:|
|문서작업(README)|docs:|
|UI 스타일링|style:|

* 커밋 메세지는 `커밋타입: 본문 (이슈번호)` 의 형식으로 작성한다. <br>
ex. `fix: change project structure to container-presentational pattern (#1)`

* 본문은 **영어작성**으로 통일한다. <br>
ex. `style: add card style (#2)`