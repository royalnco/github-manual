# GitHub 기본 사용법

이 문서는 Git과 GitHub를 처음 접하는 임직원을 대상으로, 레포지토리 개념부터 Clone·Commit·Push·Pull, 브랜치·Pull Request, Issue 활용까지 실무 흐름을 단계별로 안내합니다. 각 명령어마다 Claude Code에게 같은 작업을 자연어로 요청할 수 있는 프롬프트 예시도 함께 제공합니다.

## 전체 흐름 한눈에 보기

Claude로 만든 결과물을 웹에 게시하기까지는 아래 5단계입니다. 각 단계의 용어는 뒤에서 하나씩 설명합니다.

![전체 흐름도: Claude로 개발, 저장소 생성, 업로드, Pages 게시, 접속 확인](https://raw.githubusercontent.com/royalnco/github-manual/main/images/01-overall-flow.svg?v=2)

## 1. 기본 개념

### 1-1. Git이란

Git은 프로젝트의 변경 내용을 기록하고 추적하는 버전 관리 시스템(Version Control System)입니다. 누가, 언제, 무엇을 왜 변경했는지 기록으로 남기며, 필요하면 언제든 이전 버전으로 되돌릴 수 있습니다.

### 1-2. 핵심 용어


| 용어                       | 설명                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **레포지토리(Repository)** | 프로젝트와 관련된 모든 파일, 폴더, 그리고 각 파일의 수정 기록을 모아 놓은 저장 공간(줄여서 "레포"라고도 부름)                |
| **커밋(Commit)**           | 변경 사항을 저장하는 행위. 특정 시점의 프로젝트 상태를 스냅샷처럼 기록하며, "무엇을 왜 바꿨는지" 설명하는 메시지를 함께 남김 |
| **클론(Clone)**            | 원격 서버(GitHub)에 있는 프로젝트 전체(파일과 기록)를 내 컴퓨터로 복사해 오는 작업                                           |
| **푸시(Push)**             | 내 컴퓨터에서 만든 변경 사항(커밋)을 원격 서버(GitHub)에 업로드하는 작업                                                     |
| **풀(Pull)**               | 원격 서버(GitHub)의 최신 변경 사항을 내 컴퓨터로 내려받아 반영하는 작업                                                      |
| **브랜치(Branch)**         | 기본 코드(main)에 영향을 주지 않고 별도로 작업할 수 있는 독립된 작업 흐름                                                    |
| **Pull Request(PR)**       | 한 브랜치에서 작업한 변경 사항을 다른 브랜치(주로 main)에 반영해 달라고 제안하고 리뷰받는 절차                               |
| **이슈(Issue)**            | 버그, 기능 요청, 할 일 등을 기록하고 추적하는 게시물                                                                         |
| **머지(Merge)**            | 승인된 브랜치의 변경 사항을 `main`에 합치는 작업                                                                               |

아래 그림은 핵심 용어 6가지를 한 장으로 정리한 것입니다. 비유는 이해를 돕기 위한 보조 설명이며, 실제 업무에서는 기술용어를 그대로 사용합니다.

![용어 지도: 저장소, 커밋, 푸시, 브랜치, PR, 머지](https://raw.githubusercontent.com/royalnco/github-manual/main/images/02-term-map.svg?v=2)

## 2. 레포지토리 생성

> **주의**: `github.com` 메인 화면에서 저장소를 생성하면 Owner(소유자)가 본인 개인 계정으로 기본 선택되기 쉽습니다. 업무용 코드가 개인 저장소에 남는 것을 막기 위해, 아래 2-1 절차대로 조직 화면에서 생성하고 2-2에서 Owner를 반드시 재확인하시기 바랍니다.

### 2-1. 조직 저장소 화면으로 접속하기(권장 경로)

1. 조직 저장소 목록 페이지(`https://github.com/royalnco`)로 직접 접속합니다(북마크 등록 권장).
2. **Repositories**(저장소) 탭을 클릭합니다.
3. 초록색 **New**(신규) 버튼을 클릭합니다. 이 경로로 생성하면 Owner가 자동으로 조직(`royalnco`)으로 지정됩니다.

### 2-2. 저장소 생성 절차

1. 레포지토리 이름을 입력합니다(예: `hello-world`).
2. **화면 최상단의 Owner 항목이 `royalnco`로 되어 있는지 반드시 확인합니다.** 본인 사용자명으로 되어 있다면 드롭다운에서 `royalnco`로 변경합니다.
3. 필요하면 설명(Description)을 추가합니다.
4. 공개(Public)/비공개(Private)를 선택합니다. 회사 업무용은 원칙적으로 **Private**로 생성합니다.
5. **Add a README file** 체크를 권장합니다.
6. **Create repository**를 클릭해 완료합니다.

> [!TIP]
> **Claude Code 프롬프트 예시**: "royalnco 조직에 hello-world 라는 이름으로 비공개 저장소 만들어줘"

### 2-3. 실수로 개인 계정에 저장소를 만든 경우

1. 해당 저장소의 **Settings**로 이동합니다.
2. 하단 "위험 영역(Danger Zone)"에서 **Transfer**(전송)를 선택합니다.
3. 이전할 조직명(`royalnco`)과 확인 문구를 입력해 완료합니다.

> 원본 저장소의 Admin 권한과 대상 조직에서의 생성 권한이 필요합니다. 막히면 관리자(정보관리팀)에게 문의하시기 바랍니다.

## 3. Clone / Commit / Push / Pull 기본 흐름

레포지토리를 만든 뒤에는 **클론(가져오기) → 수정 → 커밋(저장) → 푸시(업로드)** 순으로 작업하며, 다른 사람의 변경 사항을 받아올 때는 **풀(동기화)**을 사용합니다.

### 3-1. Clone (레포지토리를 내 컴퓨터로 복사)

1. GitHub 레포지토리 페이지에서 초록색 **Code** 버튼을 클릭하고 HTTPS 주소를 복사합니다.
2. 터미널(명령 프롬프트/PowerShell/Git Bash 등)에서 아래 명령을 실행합니다.

```
git clone https://github.com/조직명/레포지토리명.git
```

명령이 완료되면 레포지토리 전체(파일 + 변경 기록)가 내 컴퓨터에 복사됩니다.

> [!TIP]
> **Claude Code 프롬프트 예시**: "https://github.com/royalnco/레포지토리명 이 저장소 로컬로 클론해줘"

### 3-2. 변경 후 Commit (저장)

1. 클론한 폴더 안에서 파일을 수정합니다.
2. 변경 사항을 확인합니다.

```
git status
```

> [!TIP]
> **Claude Code 프롬프트 예시**: "지금 이 폴더에서 뭐가 바뀌었는지 확인해줘"

3. 변경된 파일을 커밋 대상으로 추가합니다(특정 파일만 추가하려면 `git add 파일명`).

```
git add .
```

> [!TIP]
> **Claude Code 프롬프트 예시**: "변경된 파일 전부 스테이징해줘"

4. 커밋 메시지와 함께 저장합니다.

```
git commit -m "변경 내용을 설명하는 메시지"
```

> [!TIP]
> **Claude Code 프롬프트 예시**: "지금까지 수정한 내용 커밋해줘. 메시지는 '로그인 버그 수정'으로 해줘"

### 3-3. Push (원격 서버에 업로드)

```
git push origin 브랜치명
```

내 컴퓨터에서 만든 커밋이 GitHub 원격 레포지토리에 업로드되어 다른 팀원도 볼 수 있게 됩니다.

> [!TIP]
> **Claude Code 프롬프트 예시**: "지금 만든 커밋 GitHub에 push 해줘"

### 3-4. Pull (원격 서버의 최신 내용 받아오기)

다른 팀원이 먼저 작업을 푸시했을 수 있으므로, 작업 시작 전이나 푸시 전에는 항상 최신 내용을 받아오는 것이 좋습니다.

```
git pull origin 브랜치명
```

> [!TIP]
> **Claude Code 프롬프트 예시**: "GitHub 원격 저장소의 최신 내용 받아와줘"

## 4. 브랜치와 Pull Request

### 4-1. 브랜치를 사용하는 이유

별도 브랜치에서 작업하면 기본 브랜치(`main`)에 영향을 주지 않고 수정할 수 있으며, 작업 완료 후 Pull Request로 `main`에 병합(Merge)합니다.

아래 그림이 브랜치 작업의 전체 흐름입니다.

![브랜치 생성부터 커밋, 푸시, PR, 머지까지의 흐름](https://raw.githubusercontent.com/royalnco/github-manual/main/images/03-branch-pr-flow.svg?v=2)

### 4-2. 새 브랜치 만들기

```
git checkout -b 새브랜치명
```

또는 GitHub 웹 화면 상단의 브랜치 드롭다운에서 새 브랜치명을 입력해 생성할 수도 있습니다.

> [!TIP]
> **Claude Code 프롬프트 예시**: "feature-login 이라는 이름으로 새 브랜치 만들어서 작업 시작해줘"

### 4-3. Pull Request 생성 절차 (웹 인터페이스)

1. 작업한 브랜치를 GitHub에 Push합니다.
2. 레포지토리 페이지 상단의 노란색 배너에서 **Compare & pull request**를 클릭합니다.
3. 병합 대상 브랜치(base, 보통 `main`)와 작업 브랜치(compare)가 올바른지 확인합니다.
4. 제목과 설명을 작성합니다. 어떤 변경을 왜 했는지 명확히 적습니다.
5. **Create pull request**를 클릭합니다. 작업이 끝나지 않았다면 **Create draft pull request**를 선택할 수도 있습니다.

**GitHub CLI**: `gh pr create --base main --title "제목" --body "설명"`

> [!TIP]
> **Claude Code 프롬프트 예시**: "지금 작업한 브랜치로 main 기준 Pull Request 만들어줘. 제목은 '로그인 버그 수정', 설명은 '세션 만료 처리 오류 수정'으로 해줘"

### 4-4. Pull Request 리뷰 절차

1. **Pull requests** 탭에서 검토할 PR을 클릭하고 **Files changed** 탭에서 수정 사항을 확인합니다.
2. 특정 줄에 의견이 있으면 줄 번호의 주석 아이콘을 클릭해 코멘트를 남기거나, **Suggest changes**로 구체적인 수정안을 제안합니다(작성자가 그대로 커밋에 반영 가능).
3. 검토를 마쳤으면 **Review changes** 버튼을 클릭하고 다음 중 하나로 제출합니다.
   - **Comment**: 승인/반려 없이 일반 의견만 남길 때
   - **Approve**: 변경 내용에 동의할 때
   - **Request changes**: 병합 전 반드시 수정이 필요할 때

> [!TIP]
> **Claude Code 프롬프트 예시**: "이 PR(#12) 리뷰해줘. 코드에 문제 없는지 확인하고 필요하면 코멘트 남겨줘"

### 4-5. 병합(Merge)

리뷰가 승인되고 필요한 조건(리뷰 승인 수, 상태 검사 통과 등)을 만족하면 **Merge pull request** 버튼을 눌러 `main`에 병합합니다. 병합 후에는 불필요해진 작업 브랜치를 삭제하는 것이 좋습니다.

> [!TIP]
> **Claude Code 프롬프트 예시**: "이 PR(#12) 병합하고 작업 브랜치는 삭제해줘"

## 5. Issue 활용법

### 5-1. Issue 생성 방법

**레포지토리에서 직접 생성**

1. **Issues** 탭 → **New issue**를 클릭합니다.
2. 제목과 상세 설명을 입력하고, 필요하면 담당자(Assignee)·라벨(Label)·마일스톤(Milestone)을 지정합니다.
3. **Submit new issue**로 등록합니다.

**기타 생성 방법**


| 방법                 | 설명                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| 코멘트/코드에서 생성 | PR이나 파일의 특정 줄에서 "Reference in new issue"를 선택해 해당 코드와 연결된 이슈 생성 |
| GitHub CLI           | `gh issue create --title "제목" --body "설명"`                                           |

> [!TIP]
> **Claude Code 프롬프트 예시**: "이슈 하나 만들어줘. 제목은 '결제 페이지 오류', 설명은 '카드 결제 시 500 에러 발생'으로 해줘"

### 5-2. 활용 팁

- 작업 범위가 큰 이슈는 본문에 체크리스트를 작성해 진행 상황을 추적할 수 있습니다.
- 작성 중 유사한 기존 이슈가 있으면 GitHub가 자동 제안하므로, 중복 등록 전에 확인하시기 바랍니다.
- PR 설명에 `Closes #이슈번호`를 적으면 PR 병합 시 해당 이슈가 자동으로 닫힙니다.

## 6. GitHub Pages로 웹 게시하기

### 6-1. GitHub Pages란

GitHub Pages는 레포지토리에 있는 정적 파일(HTML, CSS, JS 등)을 별도의 서버 없이 웹사이트 형태로 바로 게시해 주는 기능입니다. 랜딩 페이지, 문서 사이트, 프로젝트 소개 페이지 등을 빠르게 배포할 때 활용할 수 있습니다.

> **주의**: 로얄앤컴퍼니 조직(`royalnco`)은 **GitHub Team** 플랜을 사용 중이므로, 비공개(Private) 저장소에서도 Pages 게시(빌드)가 가능합니다. 다만 **게시된 웹사이트 자체는 기본적으로 누구나 접속 가능한 공개 상태**로 열립니다. 소스 저장소가 비공개라 해도 사이트 접근을 비공개로 제한하려면 GitHub Enterprise Cloud 플랜의 Pages 접근 제어 기능이 필요하며, Team 플랜에서는 지원되지 않습니다. 따라서 외부에 노출되면 안 되는 내용은 Pages로 게시하지 않으시기 바랍니다.

아래 그림처럼 Pages는 저장소의 파일을 그대로 웹 주소로 열어 주는 방식입니다.

![GitHub Pages 동작 원리](https://raw.githubusercontent.com/royalnco/github-manual/main/images/04-pages-how-it-works.svg?v=2)

> **참고**: Pages로 만들기 어려운 기능(회원 관리, 입력값 저장 등)은 [05. 부록 Pages 가능·불가능](05-부록-Pages-가능-불가능)을 참고하세요.

### 6-2. 게시 소스 선택 방식

Pages가 어떤 파일을 웹사이트로 변환할지 지정하는 방식은 두 가지입니다.


| 방식                     | 설명                                                                        | 적합한 경우                            |
| -------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------- |
| **브랜치/폴더 지정**    | 특정 브랜치(예: `main`)의 특정 폴더(예: 루트 또는 `/docs`)를 게시 소스로 지정 | 별도 빌드 없이 완성된 HTML만 게시할 때 |
| **GitHub Actions 사용** | 빌드·배포 워크플로우를 구성해, 커밋 시 자동으로 빌드 후 게시                | React·Vue 등 빌드가 필요한 프로젝트    |

### 6-3. 설정 절차 (브랜치/폴더 지정 방식)

1. 게시할 레포지토리에 `index.html`, `index.md`, 또는 `README.md` 중 하나를 게시 소스 최상위(또는 `/docs` 폴더 최상위)에 준비합니다.
2. 레포지토리 **Settings** 탭 → 왼쪽 메뉴의 **Code, planning, and automation** 섹션 → **Pages**를 클릭합니다.
3. **Build and deployment**의 **Source**에서 **Deploy from a branch**를 선택합니다.
4. 게시할 **Branch**와 폴더(`/ (root)` 또는 `/docs`)를 선택하고 **Save**를 클릭합니다.
5. 저장 후 화면에 게시 완료 안내와 함께 접속 주소가 표시됩니다. 반영까지 최대 10분 정도 소요될 수 있습니다.

> [!TIP]
> **Claude Code 프롬프트 예시**: "이 레포지토리에 GitHub Pages 설정해줘."

### 6-4. 접속 주소 형식


| 사이트 유형                                | 주소 형식                                     | 예시                                                  |
| --------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------- |
| 조직/사용자 사이트(레포명이 `royalnco.github.io`인 경우) | `https://<조직 또는 사용자명>.github.io`      | `https://royalnco.github.io`                         |
| 프로젝트 사이트(그 외 일반 레포명)          | `https://<조직 또는 사용자명>.github.io/<레포지토리명>/` | `https://royalnco.github.io/hello-world/`             |

## 7. 올리기 전 3가지 확인

저장소에 올리거나 웹에 게시하기 전에 아래 세 가지를 확인하세요.

![올리기 전 확인: 조직 저장소, 공식 게시 수단, 비밀정보 제외](https://raw.githubusercontent.com/royalnco/github-manual/main/images/05-before-upload-checklist.svg?v=2)

## 참고 자료

- [Git 정보](https://docs.github.com/ko/get-started/using-git/about-git)
- [Hello World 가이드](https://docs.github.com/ko/get-started/start-your-journey/hello-world)
- [레포지토리 빠른 시작](https://docs.github.com/ko/repositories/creating-and-managing-repositories/quickstart-for-repositories)
- [레포지토리 이전하기](https://docs.github.com/ko/repositories/creating-and-managing-repositories/transferring-a-repository)
- [Pull Request 만들기](https://docs.github.com/ko/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [Pull Request에서 제안된 변경 내용 검토하기](https://docs.github.com/ko/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [이슈 생성하기](https://docs.github.com/ko/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)
- [GitHub Pages 사이트 만들기](https://docs.github.com/ko/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [GitHub Pages 제한 사항](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [GitHub Pages 사이트 공개 범위 변경하기](https://docs.github.com/en/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)

---

Last Updated: 2026-12-11
