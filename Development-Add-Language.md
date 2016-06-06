i18n message 추가
===

JSBoard에 지원하지 않는 언어를 추가하기 위한 방법을 이 문서에서 취급한다.

 * 영문 언어 파일을 "2자리 국가코드.php" 로 복사 한다.
  * 언어 파일 위치 : jsboard/include/LANG
```bash
[root@host jsboard]$ cd include/LANG
[root@host jsboard]$ cp -af en.php jp.php
```
 * 복사한 파일의 내용을 번역 한다.
 * 해당 언어를 사용할 default theme를 생성한다.
  * 테마 이름은 2자리 국가 이름 대문자를 사용한다.
  * 예) JP-theme
  * 테마 작성에 대해서는 [[JSBoard 테마 작성 문서|Development/Make-Theme-Template]]를 참고 한다.