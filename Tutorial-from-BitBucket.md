# Cheat Sheet 

[https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

# Setting up 

## `git init` 

### `--bare` vs non-bare 

`--bare` 플래그가 붙으면 해당 영역에서는 오직 push나 pull만 가능하다. 즉, 이 스토리지는 개발을 위한 행위(add, commit)등은 불가능하다. 즉 bare flag로 만든 git은 오직 소스 저장소 역할만 한다. 

## `git clone`

몇가지 유용한 명령어를 기억해두자. 

```{git}
git clone -depth=1 <repo>
```

가장 최근에 커밋된 깃만을 가져온다. 

```{git}
git clone -branch new_feature git://remoterepository.git
```

`new_feature` 브랜치를 카피해온다. 일반적인 구조로 사용하면  `master` branch를 복사해온다. 

## URL protocols 

깃헙 기준으로 설명하자. 

  1. ssh `git clone ssh://git@github.com:anarinsk/repo.git`
  2. git `git://host.xz[:port]/path/to/repo.git/`
  3. http(s) `http[s]://host.xz[:port]/path/to/repo.git/`


# Saving 

## `git add` 
## `git commit` 
## `git diff` 
## `git stash` 
## `.gitignore`

# Inspecting 

# Undo 

# Rewrite History 

#