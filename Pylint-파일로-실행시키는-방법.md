# Pylint 파일로 Option 적용하기

1. .pylintrc 라는 이름의 rcfile 생성하여 주세요.

```Bash
pylint --generate-rcfile > .pylintrc
```

2. pylint 공식문서를 참고하여 .pylintrc를 설정하여 주세요.

3. 다음의 명령어를 사용하여 .pylintrc가 적용된 결과를 볼 수 있습니다.
```Bash
pylint <.py> --rcfile=<.pylintrc의 경로>
```