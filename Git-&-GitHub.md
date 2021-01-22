Welcome to the favorites-site wiki!

# Git Bash

## git 저장소 만들기 
#### git
Git 기본 명령어에 대한 안내

#### git init
로컬 저장소 만들기 
소스트리: + > create 

#### git config --global user.emil "GitHub의 계정 정보 email"
#### git config --global user.name "jhyounyaho"
GitHub 계정 정보 등록 
소스트리: 저장된 정보로 자동 연결 

#### git status 
파일 상태를 볼 수 있다.
Untracked files 
소스트리: 파일 상태 

## 현재 시점을 저장하기 
#### git add REAME.txt 
커밋에 추가할 파일 선택
소스트리: 파일상태 > +

#### git add -A
#### git add .  

#### git commit -m "커밋에 대한 상세 설명"
설명을 잘 적어놓아야 이 파일을 왜 만들었는지, 왜 수정했는지 알 수 있고, 해당 버전을 찾아 그 버전으로 코드를 바꾸기 수월하다. 
소스트리: 파일상태 > 하단 메시지 작성 > 커밋 

#### git log
                                                                                           
커밋한 로그 확인 
ex) 
commit 5c9efddee027b564cef910cee1a4e3f712c0c4aa (HEAD -> master)                      Author: jhyounyaho                                                                                                 Date:   Sat Jan 2 22:56:45 2021 +0900                                                                                                                                                                                                                                                          설명 업데이트                                                                                                                                                                                                                                                                                 commit a02ae7a015cc1bde91180396125e9699d6bc2e12                                               Author: jhyounyaho                                                                                                                                            Date:   Sat Jan 2 22:55:05 2021 +0900                                                                                                                                                                                                                                                                    사이트 설명 추가         

#### git log --graph --all --decorate 
소스트리에서 보는 것 처럼 git history 를 시각적으로 볼 수 있다.                                              
                                        
## 과거로 돌아가기 - Reset
#### git reset 커밋번호 --hard 
과거로 돌아가기 - 원하는 지점으로 파일을 되돌릴 수 있다.
특징 : 이전 log 삭제 
소스트리: history > log 우클릭 > 이 커밋까지 현재 브랜치를 초기화 > hard

## 과거로 돌아가기 - Revert
#### git revert 커밋번호 
과거로 돌아가기 - 원하는 지점으로 파일을 되돌릴 수 있다.
특징 : 이전 version의 상태로 돌아가고 새로운 캡슐로 (log) 로 저장된다. 
소스트리: history > log 우클릭 > 이 커밋까지 현재 브랜치를 초기화 > Mixed 

## 평행우주 넘나들기 - branch 
#### git branch 브랜치명
브랜치 생성
소스트리: 브랜치 

#### git checkout 브랜치명
해당 브랜치로 체크아웃 
소스트리: 브랜치명 더블클릭 

#### git branch 
현재 로컬 저장소 브랜치 종류 확인

#### git branch -a 
현재 로컬, 원격 저장소 브랜치 종류 확인 

#### git checkout -b 브랜치명
브랜치 생성 및 바로 체크아웃 된 

#### git checkout -f 브랜치명
브랜치 생성 및 바로 체크아웃 된 

#### git checkout -b 브랜치명 원격브랜치명(origin/브랜치명)
원격 저장소 브랜치를 로컬 저장소 브랜치에 추가함 
소스트리: 브랜치명 우클릭 > 삭제 

#### git push -D 원격명 브랜치명
브랜치 삭제 
ex) git push -D origin cat 

## 다른 우주에서 가져오기 - Merge          
#### git merge 변화를 가져 올 브랜치명            
주의 : 병합할 branch 로 checkout 한 상태여야함.           
ex)              
git checkout master           
git merge my-idea                  
소스트리: 브랜치 우클릭 > 현재 브랜치로 병합 

## 다른 우주에서 가져오기 - Rebase 
한줄로 병합 
git rebase 브랜치명 
소스트리: 브랜치 우클릭 > 현재 브랜치로 재배치  

## 브랜치 삭제 
git branch -D 브랜치명 
소스트리: 브랜치 우클릭 > 삭제 

## 충돌 
충돌된 소스 중 남길 부분만 제외하고 삭제 > 저장 > git add > git commit > :wq 

===========

## git remote add origit 레포지토리 주소
원격저장소에 커밋을 올리기 위해 원격저장소 주소를 입력한다. 

## git push origin master
푸시: 로컬저장소에 있는 커밋들을 push 명령어로 원격저장소에 올린다. 

## git checkout                                                     
체크아웃하다:checkout으로 원하는 지점으로 파일을 되돌릴 수 있다. 
특징 : 이전 log 존재 
git checkout a02ae7a015cc1bde91180396125e9699d6bc2e12
git checkout a02ae7a
되돌리려는 커밋의 앞 7자리 커밋 아이디 or  전체 커밋 아이디

git checkout  -
최신 커밋으로 되돌리기 

## git clone 레포지토리 주소 .
clone으로 다운 받아야 log 볼 수 있다. 
. 은 현재 디렉토리에 클론 받겠다는 의미 

## git fetch
원격저장소와 맞추는 명령어
소스트리: 패치

## git pull origin master
풀: 원격저장소에 새로운 커밋이 있다면 그걸 내 로컬저장소에 받아오라는 명령어 
소스트리: Pull 

## GitHub 저장소 만들기
#### git remote 
현재 원격저장소 확인 

## 다루지 않을 파일 설정
.gitignore 
ex) package, 보안(pwd)

## Github의 소스 내려받기 

## 작업 주고받기 
## 브랜치 주고받기 
## 충돌 해결하기 



## git show <커밋번호>

## git cherry-pick <커밋번호>
커밋추가 