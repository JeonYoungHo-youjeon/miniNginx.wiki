# 1. Commit

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `refactor` : 코드 리팩토링
- `test` : 테스트 코드 관련

<br/>  

# 2. Branch
## 2.1. git-flow
```
1. 페이지단위 작업에 대한 이슈를 생성한다.
2. Feature branch를 생성한다.
3. Add - Commit - Push - Pull Request - Merge의 과정을 거친다.
   i. Merge 중 문제가 생기면 회의시간을 이용해 해결한다.
4. main ←(pr) 수정 파일명/기능_아이디
5-1. pr 은 만든 사람/처음 확인한 사람/마지막에 확인한 사람 중 마지막에 확인한 사람이 merge하기 + 브랜치도 삭제
5-2. 처음 확인한 사람은 코드리뷰 후 댓글 남기기
6. 종료된 Issue와 Pull request의 Label과 Project를 관리한다.

```
<br/>

- `main` : 라이브 서버에 제품으로 출시되는 브랜치.
- `수정 파일명/기능_아이디` : 하위 브랜치. 개발하는 기능 단위로 나눔.

<br/>  

## 2.2. branch 예시
```
main
  │ 
  │── Request/timeout_youjeon    
  │── Parser/listen_kangkim
  │── Response/chunked_youngpar
  │── ... 
  │        
   
```