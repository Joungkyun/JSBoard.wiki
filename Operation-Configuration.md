JSBoard 설정 파일
===

##1. 전체 설정 파일

 * [[config/global.php|Global Configurations]]

##2. 각 게시판 설정 파일

 * ___data/*/config.php___
 * 각 게시판의 admin page 에서 설정을 하면 된다

##3. admin mode의 전역 변수 설정
 * JSBoard 전체 관리자의 우축 하단의 전역변수 설정은 2가지의 설정을 할 수 있음

   ![관리자 화면 캡쳐 이미지](https://raw.githubusercontent.com/Joungkyun/joungkyun.github.com/master/project/imgs/wholeadmin.jpg)
   ![전역 변수 설정 캡쳐 이미지](https://raw.githubusercontent.com/Joungkyun/joungkyun.github.com/master/project/imgs/global.jpg)

 * 1번 항목인 [[config/global.php|Global Configurations]]를 웹상에서 설정 가능
 * 게시판 글 등록을 제한을 위한 문자열 필터 (SPAMER LIST)
   * SPAMMER LIST에는 글내용중 들어 있으면 거부할 단어를 한 줄씩 등록한다.
   * 일단 이것을 사용하기 위해서는 jsboard/config에 spam_list.txt라는 파일이 존재해야 하며, 웹 서버 작동 유저에게 쓰기 권한이 있어야 한다.
   * 제일 마지막에 빈 줄이나 공백 문자가 있으면 안된다.
   * Perl 호환 정규식 (PCRE) 사용