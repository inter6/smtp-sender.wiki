# 그냥 실행하라

빌드에서 생성한 smtp-sender.jar 를 실행하면 된다. 물론 Java 6 이상이 설치되어있어야 한다.


## smtp-sender.sh/bat

이 애플리케이션은 현재 설정한 값들을 파일로 저장하는 기능이 있다. 그런데 jar 파일을 그냥 실행하면 세이브 파일을 자동으로 로딩하지 못하고, Load 버튼을 눌러서 수동으로 불러줘야 한다. 겁나 귀찮다.

그래서 별도의 스크립트 파일에 세이브 파일을 지정하여 실행하면 자동으로 로딩해준다. 일단 이게 Java 로서는 최선이다..

하여간 이 스크립트 파일을 까면 다음과 같은 의미를 가지고있다.

`SET APP_HOME=D:\opt\smtp-sender` // smtp-sender.jar 가 위치해있는 디렉토리

`SET APP_NAME=smtp-sender` // 딱히 어디에 쓰지는 않는데, 그냥 그대로 냅둔다.

`SET APP_CONFIG=%APP_HOME%/config/default.config` // 자동으로 불러올 세이브 파일의 경로

`SET DEFAULT_ENCODING=utf-8` // 기본 인코딩, 아직 UTF-8 외의 다른 인코딩으로는 테스트해보지는 않았다.

`SET JAVA=D:\java\sdk\jdk6\bin\java` // java 실행 파일의 경로 (JAVA_HOME이 아닌, 실제 java 경로인 것에 주의)

`SET JAVA_OPTS=-server -Xms128M -Xmx256M -Dibm.stream.nio=true` // 그 외 Java 옵션들인데 필요하다면 수정하면 된다.

`%JAVA% -jar %JAVA_OPTS% -Djob=%APP_NAME% ...` // 위에 놈들을 조합해서 실행시키는 라인