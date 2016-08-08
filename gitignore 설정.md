# `.gitignore` 파일 설정

- git은 프로젝트 폴더에서 관리하고자 하는 파일을 추적하고 파일을 관리한다.
- git 설치 후, 프로젝트 폴더에서 git을 초기화한다. 초기화 하면서 파일이 git에 등록되고 이 파일들은 수정, 삭제 등의 작업이 이루어질 때마다 git이 인식하며 관리된다.
- `.gitignore` 파일은 이렇게 관리되는 파일들 중 관리하지 않을 파일을 지정하는 역할을 한다.
- `.gitignore`에 등록된 경로, 파일은 git에서 무시되는데 주로 build하면서 생성되는 파일이나 temp파일 등이다.

# `.gitignore` 파일을 적용하는 기본 과정
1. `.gitignore` 파일을 만들다.
2. 그 안에 제외할 경로, 파일 등을 등록한다.

# gitignore.io
- 과정은 간단하지만 `.gitignore` 파일에 등록되어야 할 경로나 파일이 무엇인지 잘 모르는 경우가 많다.
- 왜냐하면 Programming Language IDE¸ Build Tool, Dependency Management Tool 등등 각 프로젝트마다 추적하지 않을 파일이 다르기 때문이다.
- 이런 경우에 유용한 사이트가 있다.
- 바로 www.gitignore.io 이다.
- www.gitignore.io 에 접속하여 프로젝트에서 사용하는 언어, IDE 등을 입력하면 자동으로 `.gitignore` 파일을 만들어준다.
- `.gitignore`를 처음 만들거나 프로젝트에 의존성이나 tool이 추가되서 추적하고 싶지 않은 파일이 있을 때 참고하면 좋다.

# gitignore.io에 접속해서 `java`, `gradle`, `eclipse`를 추가하고 Generate 한다.

- 아래와 같은 텍스트가 만들어진다.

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

# `.gitignore` 파일 적용

- 프로젝트 폴더로 이동한다.
    ```
    mepark@~$ cd git-repository/todolist
    ```
- `.gitignore` 파일을 저장하기 전 현재 상태를 확인해보자.
- git으로 관리하고 싶지 않은 경로나 파일들이 보인다.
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

- `.gitignore` 파일을 생성한다.
- gitignore.io에서 generate된 결과를 복사해서 붙여넣고 저장한다.
    ```
    mepark@todolist(master)*$ nano .gitignore
    ```

- 마지막으로 추적하지 않기를 바라는 경로, 파일이 제외되었는지 확인해보자.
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
