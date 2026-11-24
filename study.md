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