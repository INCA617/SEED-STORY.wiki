[[TableOfContents]]
== 5월 20일 ==
 * git init = Initializing
  * /.git/폴더 생성 < git에 대한 기본적 내용을 저장하는 폴더를 생성한다.(commit, log등등)
 * git status
  *  .git파일의 상태
 * git add 파일.확장자
  * .git 폴더에 파일내역을 저장(내용, 시간) commit을 하기전 간단하게 내역을 지정하는 형태?
 * git commit (-m "파일이름")
  * "파일이름"을 commit함, ():이름저장 -m 메세지 저장
 * git log
  * commit 내역을 볼수있음
  * author 사용자
  * date 날짜
 * git remote add origin https://~
  * origin : 서버의 이름
  * 주소
 * git push (-u origin master)
  * commit 과정이후 master 를 origin에 push한다. (저장)
  * -u:앞으로 생략하겠다, 다시 안써도됨, 다시 쓰려면 쓰면됨
 * git pull origin master
  * origin에서 master로 파일을 빼오겠다. (생략가능 : -u)
 * git diff HEAD
  * diff : 비교
  * HEAD : 가장 최근 두개