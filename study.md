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
```bash
git checkout master
```

싹 갈아엎어 봅시다. 이렇게 합니다
```bash
git reset --hard <commit_id>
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

