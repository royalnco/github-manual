# 부록. 올리기 전에 확인: Pages로 되는 것과 어려운 것

GitHub Pages는 **서버(Backend, 요청을 받아 처리하는 컴퓨터 쪽 프로그램)가 없는** 정적(Static) 호스팅입니다. 저장소의 HTML·CSS·JS 파일을 그대로 보여 주기만 하므로, 만들려는 기능에 따라 Pages만으로는 어려울 수 있습니다. 게시 전에 아래 그림으로 먼저 확인하세요.

![Pages로 가능한 것과 어려운 것](https://raw.githubusercontent.com/royalnco/github-manual/main/images/06-pages-limits.svg?v=2)

## 왜 어려운가요

- **서버가 없습니다.** GitHub Pages는 PHP, Ruby, Python 같은 서버 사이드 언어를 지원하지 않습니다.
- **코드가 공개됩니다.** 저장소가 Private이어도 게시된 사이트는 인터넷에 공개됩니다. 그래서 화면 코드 안에 API 키 같은 비밀키를 넣으면 누구나 볼 수 있습니다.
- **민감한 입력은 받지 않습니다.** GitHub는 Pages 사이트로 비밀번호나 카드번호 같은 민감한 정보를 주고받지 않도록 안내합니다.

## 기능별 정리

| 하고 싶은 것 | Pages만으로 | 이유 |
| ---- | ---- | ---- |
| 소개 페이지, 매뉴얼, 정적 자료 | 가능 | 파일을 그대로 보여 주면 됨 |
| 회원 관리 | 어려움 | 회원 정보를 저장·확인할 서버 필요 |
| 입력값 저장(DB) | 어려움 | 데이터를 저장할 서버·DB 필요 |
| 파일 업로드 수신 | 어려움 | 파일을 받을 서버 필요 |
| 메일 발송 | 어려움 | 발송 서버와 비밀키 필요 |
| 비밀키(API 키)가 필요한 기능 | 어려움 | 화면 코드에 넣으면 공개됨 |

## 대안

- 서버 기능이 필요하면 **Vercel**을 검토하세요. Vercel Functions로 서버 쪽 코드를 실행할 수 있습니다.
- 보안이 필요한 기능(회원 정보, 사내 데이터 연동 등)은 만들기 전에 **정보관리팀**에 문의하세요.
- 서비스 정책과 한도는 바뀔 수 있으니 이 내용은 공식 문서로 다시 확인하세요.

## 참고 자료

- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [Vercel Functions](https://vercel.com/docs/functions)

---
Last Updated: 2026-12-11
