Source 
http://webclub.tistory.com/317

- 여기서 로컬이란 내 컴퓨터의 저장소를 의미한다. 
- 버전 관리를 위해서는 로컬에서부터 이를 위한 작업 및 단계 정의가 필요하다. 

# Basic concepts 

![](https://git-scm.com/figures/18333fig0106-tn.png) 
![](https://t1.daumcdn.net/cfile/tistory/2171D43E56ADC9F018) 

## working directory : <kbd>wd</kbd> 
- 로컬 파일들로 구성된 작업 공간  

### File status 
1.  <kbd>tracked</kbd>
  - unmodified, modified, staged
2. <kbd>untracked</kbd>

## staging area : <kbd>index</kbd> 
- 워킹 디렉토리의 수정 사항 중에서 나중에 커밋을 위해서 빼둘 파일들을 지정 
- 명령어: `add`
## commit : <kbd>HEAD</kbd> 
- staging area의 내용을 실제로 로컬 파일로 확정하는 최종 확정본을 의미 
- 명령어: `commit`

처음에 클론했을 경우 모든 파일은 tracked + unmodifed 상태 

# Walk-through by git command 

## status 
- 현재 wd의 상태를 파악한다. 

```cmd
> git status
On branch master
On branch master nothing to commit, working directory clean
```

- 현재 <kbd>master</kbd> 브랜치에 있다. 
- 이 브랜치에 현재 커밋할 내용이 없고(즉 스테이징된 내용이 없고), 워킹 디렉토리에서도 변경된 것이 없다. 

## add 
- <kbd>wd</kbd> &rarr; <kbd>index</kbd>. Make selected files to be staged. 
- `git status`로 확인해보면 다음과 같다. 

```cmd
> git add README
git status 
On branch master Changes to be committed: 
  (use "git reset HEAD ..." to unstage) new file: README
```

## commit 
- <kbd>index</kbd> &rarr; <kbd>HEAD</kbd>. Make files in the index to be committed 

```cmd 
git commit -m "변경된 메시지 내용을 입력"
```

- add & commit 

```cmd 
git commit -am "변경된 메시지 내용을 입력"
```

## rm 
- <kbd>index</kbd> &rarr; <kbd>wd</kbd> 
- wd의 파일도 지워진다!
- 만일 `rm`으로 지우지 않고 그냥 폴더, 디렉토리에서 지웠다면? 
  - `git status`로 확인해보면, 이 경우는 unstaged 상태가 된다. 즉, <kbd>index</kbd>에 올라가지 않는 파일이 삭제되어 버린 것이다. 따라서 제대로 commit을 진행하려면 indexing이 되어야 한다. 

