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

### 3. 동적 링크 페이지 만들기
  - ```{% %}```: 장고 템플릿 태그
  - ```urls.py```파일의 ```urlpatterns```에 ```path('{path}/<타입:변수>', {view의 method}, name={template에서 사용할 별명})```와 같이 추가
  - ```views.py```에 ```def 이름(request, 변수):```를 추가

    #### 실습
    ```
    # urls.py

    from blog.views import post_detail


    urlpatterns = [
      path('post-detail/<int:pk>', post_detail, name='post-detail'),
    ]
    ```

    ```
    # views.py

    def post_detail(request, pk):
      # 가장 마지막에 작성한 Post의 title과 text를 출력해준다
      # order_by와 get을 사용
      # 또는 order_by와 인덱싱 ([0])을 사용
      # 또는 order_by와 first()또는 last()를 사용
      # post.order_by('-created_date').first()

      post = Post.objects.filter(pk=pk).first()
      return render(request, 'post_detail.html', {'post': post})
    ```

    ```
    # post_list.html

    {% for post in post_list %}
        <div>
            <p>published: {{ post.published_date }}</p>
            <h1><a href="{% url 'post_detail' pk=post.pk %}">{{ post.title }}</a></h1>
            <p>{{ post.text|linebreaksbr }}</p>
       </div>
    {% endfor %}
    ```

    #### 추가) 장고 shell 사용 시, 자동으로 필요한 라이브러리 import 시키기
    - 아래와 같이 터미널에서 ```django-extensions```을 설치 후,
      ```
      $ pip install django-extensions
      ```

    - ```settings.py```파일의 ```INSTALLED_APPS```에서 아래 코드를 추가.
      ```
      # 3rd-party apps
      'django_extensions',
      ```
    - 실행은 터미널에서 ```./manage.py shell_plus``` 로 실행 할 수 있다.
    - 참고. [링크](https://stackoverflow.com/questions/4863301/automatically-import-models-on-django-shell-launch)
