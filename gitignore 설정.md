# .gitignore 파일 설정

- git은 프로젝트 폴더에서 관리하고자 하는 파일을 추적하고 파일을 관리한다.
- git을 설치 후 프로젝트 폴더에서 git을 초기화한다. 초기화 하면서 파일이 git에 등록되고 이 파일들은 수정, 삭제 등의 작업이 이루어질 때마다 git이 인식하며 관리된다.
- .gitignore 파일은 이렇게 관리되는 파일들 중 관리하지 않을 파일을 지정하는 역할을 한다.
- .gitignore에 등록된 경로, 파일은 git에서 무시되는데 주로 build하면서 생성되는 파일이나 temp파일 등이다.

# .gitignore 파일을 적용하는 기본 과정
1. .gitignore 파일을 만들다.
2. 그 안에 제외할 경로, 파일 등을 등록한다.

# gitignore.io
과정은 간단하다. 허나 .gitignore파일에 등록되어야 할 경로나 파일이 무엇인지 잘 모르는 경우가 많다.
개발 언어나 IDE¸ Build Tool, 의존성 관리 Tool 등등 각 프로젝트마다 추적하지 않을 파일이 다르기 때문이다.
이런 경우에 유용한 사이트가 있다.

바로 www.gitignore.io 이다.

www.gitignore.io 에 접속하여 프로젝트에서 사용하는 언어, IDE 등을 입력하면 자동으로 .gitignore 파일을 만들어준다.
gitignore를 처음 만들거나 프로젝트에 의존성이나 tool이 추가되서 추적하고 싶지 않은 파일이 있을 때 참고하면 좋다.

```

# Created by https://www.gitignore.io/api/java,eclipse,gradle

### Eclipse ###

.metadata
bin/
tmp/
*.tmp
*.bak
*.swp
*~.nib
local.properties
.settings/
.loadpath
.recommenders

# Eclipse Core
.project

# External tool builders
.externalToolBuilders/

# Locally stored "Eclipse launch configurations"
*.launch

# PyDev specific (Python IDE for Eclipse)
*.pydevproject

# CDT-specific (C/C++ Development Tooling)
.cproject

# JDT-specific (Eclipse Java Development Tools)
.classpath

# Java annotation processor (APT)
.factorypath

# PDT-specific (PHP Development Tools)
.buildpath

# sbteclipse plugin
.target

# Tern plugin
.tern-project

# TeXlipse plugin
.texlipse

# STS (Spring Tool Suite)
.springBeans

# Code Recommenders
.recommenders/


### Java ###
*.class

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files #
*.jar
*.war
*.ear

# virtual machine crash logs, see http://www.java.com/en/download/help/error_hotspot.xml
hs_err_pid*


### Gradle ###
.gradle
/build/

# Ignore Gradle GUI config
gradle-app.setting

# Avoid ignoring Gradle wrapper jar file (.jar files are usually ignored)
!gradle-wrapper.jar

# Cache of project
.gradletasknamecache

# # Work around https://youtrack.jetbrains.com/issue/IDEA-116898
# gradle/wrapper/gradle-wrapper.properties
```











mepark@~$ cd git-repository/todolist

```
mepark@todolist(master)*$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.classpath
	.gradle/
	.project
	.settings/
	bin/
	build.gradle
	gradle/
	gradlew
	gradlew.bat
	src/

nothing added to commit but untracked files present (use "git add" to track)
```

```
mepark@todolist(master)*$ nano .gitignore
```
.gitignore에서 generate된 결과를 복사해서 붙여넣고 저장.


```
mepark@todolist(master)*$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.gitignore
	build.gradle
	gradle/
	gradlew
	gradlew.bat
	src/

nothing added to commit but untracked files present (use "git add" to track)
```
