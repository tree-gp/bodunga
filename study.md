# Git 초기 설정 및 기본 흐름

### 1. Git 버전 확인
설치 여부와 현재 버전을 확인합니다.
```bash
git --version

```

대충 폴더를 만들어 준 다음 vscode에서 실행합니다.
(여기서 . <- 현재 폴더라는 뜻이겠죠)
```bash
mkdir git_tutorial
cd git_tutorial
touch dweb.md
code .
```
기본 유저 정보를 등록합니다. 이름과 이메일 같은 정보를  
**git config --global**로 등록 가능합니다

``` bash
git config --global user.name "name"
git config --global user.email "email@inu.ac.kr"  
```

확인도 가능
```bash
git --list
```  

git init!

<img src="image.png" width="300" height="200" alt="설명" />

```bash
git init
```

이제 git이 만들어졌습니다.  
내가 작업중인 파일을 git stage에 올려볼까요
```bash
git add study.md
git status
```
M -> Modified로 바뀝니다.  

이제 커밋해볼까요
```bash
git commit -m "first commit"
```
---
방금 이 위까지 커밋을 마쳤습니다.  
브랜치로 가서 함 봐야겠죠?

![alt text](image-1.png)

대충 잘 들어온 거 같긴 합니다.

time travel은 가능합니다. 이 명령어를 살펴보시죠

```bash
git checkout <commit_id>
```

현실로 돌아올 시간입니다. 이렇게 하죠
(파일도 checkout 가능)
```bash
git checkout master
```


싹 갈아엎어 봅시다. 이렇게 합니다
```bash
git reset --hard <commit_id>
```

A -> B -> C -> B'처럼 쓸 수 있대
```bash
git revert <commit_id>
```

새로운 브랜치를 만들 수 있습니다.  
```bash
git branch <branch 이름>
git checkout <branch 이름> #브랜치 간 이동
```

브랜치 삭제하는법
```bash
git checkout master
git branch -D <branch 이름>
```

브랜치 만들자마자 checkout 하는법
```bash
git checkout -b <branch 이름>
```
---
이틀차입니다. 오늘은 이것 배워보다
```bash
git checkout master
git merge <branch 이름>
```
합치는겁니다. 브랜치의 기능이 합쳐져요

---
자 3일차입니다 게으른새끼
```bash
git rebase <branch 이름>
```
merge랑은 다르게 기록도 안 남기고 싹 합침  
실무에서 이거 쓰면 뺨맞기 좋겠죠?  
취소하게 해 줘!!!
```bash
git --abort
```
그 소원, 이루어 주마...

# Git hook
### 1. 이게 뭡니까?
커밋 직전에 오류랑 그런 거 없나? 하고 봐주는 친구 입니다.  
.git/hooks/ 안에 들어있대요  
근데 이거는 git에 안올라감, 그래서 번거로움  
도와줘요 허스키

### 2. Husky
그 요청, 들어주도록 하마. (hippo)

```bash
#설치하는 법
npm init
npm install --save-dev husky
npx husky init
```
이렇게하면 컴파일 설정파일 파일파일(엌ㅋㅋ)도 나눠쓸 수 있다  

이것은 linter 입니다.
```bash
npm install --save-dev eslint @eslint/js
touch eslint.config.js
```
린터는 문자열같은거랑 꼬롬한거를 미리 잡아줘요  
값이 안 바뀌는데 상수로 선언 안했다던가 만들어놓고 변수를 안 썼다던가

이런걸 미리 잡아주는 학생

### 3. github
그렇습니다 이제 어떻게 써야 하는줄 알아야 하구요  
일단 github 저장소부터 등록해 둡시다

### 1. 내 로컬 저장소 ↔ GitHub 연결하기
```bash
git remote add origin <내_깃헙_주소>   # 주의: 별명(origin)이 먼저, 주소가 나중!
git remote -v                          # 제대로 연결됐는지 주소 확인
```

이러면 니 깃허브 주소를 'origin' 하나로 딸깍 부를 수 있습니다.

내가 만든 파일, 원격 깃허브에 올리고 싶다구요?

```bash
git push origin master
```
브랜치를 새로 올리고 싶어도 위에거랑 비슷하게 하시면 됩니다.  
만약에 내가 github에 올려놓은 걸 확인해야겠다?
```bash
git pull origin master
```

아 니 저장소에 있는 프로젝트를 나에게 주세요

```bash
git clone <니 친구 깃헙 주소>
```

팀작업하는 두 가지 방법  

### 1. 내가 직접 push 가능하다  

1. git clone <팀_저장소_주소>

2. 작업 전 최신화: git pull origin main

3. 내 브랜치 파서 작업: git checkout -b feature/기능 → 수정 → add → commit

4. 내 브랜치를 원격에 올림: git push origin feature/기능

5. GitHub 웹에서 Pull Request(PR) 생성 → 팀원 확인 후 main에 Merge

git clone vs pull 차이
결론부터 말하면 전체 새로 설치 vs 업데이트 정도 차이

pull하면 변경사항 바뀌어서 merge 되는듯?

사실 push하는 것은 브랜치 단위이니깐 그것도 알아두자