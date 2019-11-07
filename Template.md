### 1. Template 이란?
  - 아키텍쳐 패턴 중 하나인 MVC 패턴에 대칭 되는 장고의 MTV 패턴 에서 MVC의 View에 해당한다.
  - MTV
    - M은 Model로 MVC의 Model과 동일.
    - T는 Template으로 MVC의 View에 해당.
    - V는 View로서, MVC의 Controller 역할을 하며, MVC의 View와 헷갈리지 말아야 함.


### 2. CSS란?
  - CSS는 Cascading Style Sheets 약자로, HTML, XHTML, XML 같은 문서의 스타일를 꾸밀 때 사용하는 스타일 시트 언어.
  - 부트스트랩: 유명한 HTML과 CSS프레임워크로 예쁜 웹사이트를 만들 수 있음.
    - 참고: [부트스트랩](https://getbootstrap.com/)

  - 부트스트랩을 이용하려면, ```.html```파일 내 ```<head>```에 아래 링크를 넣어 주거나, 위 부트스트랩 사이트에서 다운로드 받은 후 파일을 추가 하는 방법이 있다.
    ```
    <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
    <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap-theme.min.css">
    ```

    #### 정적 파일 로딩
    - 정적 파일 경로를 사용해서 파일을 로딩하려면, ```settings.py``` 파일에서 아래와 같이 정적 파일 경로를 지정 해 준다.
      ##### ps. 주의할 점은 정적 디렉터리 경로가 하나이더라도 반드시 list나 tuple로 담아야 한다
      ```
      STATICFILES_DIRS = [
        os.path.join(BASE_DIR, 'static'),
      ]
      ```
    - 그리고 정적 파일 사용을 원하는 html 파일에 ```{% load static %}```를 추가한다.

####


