# Editor로 MIME을 만들어서 보내자.

사용자가 MIME 구조에 대한 레이아웃을 만들고 Part 종류별로 데이터를 채워넣은 다음, 그 구조 그대로인 MIME을 전송할 수 있는

..그런 미친 짓을 제공하고있다. (다음 릴리즈에는 EML 파일에서 로딩할 수 있게 할 것이다. 언젠가는)

이 MIME 에디터의 장점은 사용자가 직접 MIME 구조를 구성하여 보낼 수 있다. 물론 제목이나 내용은 애플리케이션이 알아서 인코딩하여 보내준다. 어떤 값으로 인코딩할지 사용자가 지정할 수 있다.

제공하는 Content-Type은 multipart/mixed,alternative,related 와 text/plain,html 및 실상은 application/octet-stream 인 첨부 파트를 구성할 수 있다. 그 외는 다음 릴리즈에, 언젠가는 말이다.

이 Content-Type 만으로도 다양한 MIME을 만들 수 있는데, 전형적인 MIME 구조인 mixed에 alter와 첨부 파트가 있고 alter에는 text와 html이 있는 형식, 또는 related를 엮어서 인라인 이미지를 첨부하는 것도 가능하다. 이 때의 cid 도 커스텀하게 만들 수 있도록 Content-ID 헤더를 편집할 수 있다.

구성한 MIME은 `View` 버튼을 눌러서 실제로 어떻게 MIME이 만들어졌는지도 확인할 수 있다.

> 이상한 MIME을 만들어서 메일 서버로 보내면 메일 개발자나 관리자가 싫어할 수도 있으니 주의해야한다.