# 암호화된 Config 다루기

Config파일에 접속정보 및 계정정보가 노출되어 보안상의 이슈가 발생할 수 있기 때문에 본 페이지를 만들게 되었습니다.

본 문서는 secureconfig 라는 오픈소스를 이용합니다.

```Bash
$ pip install secureconfig
```
를 통해 손쉽게 설치하실 수 있습니다.

모든 모듈들에 적용하기에는 시간이 오래걸려 필요할 때 마다 손쉽게 참고하실 수 있도록 간략한 정보와 사용방법만 기재하여 놓습니다.

암호화는 python-secureconfig 라이브러리를 사용하며 이 문서는 해당 라이브러리의 공식 사이트인 

https://bitbucket.org/nthmost/python-secureconfig 를 참고하였습니다.

필요시 공식 사이트를 참조하세요.

## Overview
해당 모듈은 AES-128-CBC 암호화 방법을 채택합니다.

기본적을 ConfigParser 라이브러리의 서브클래스입니다.

ConfigParser와 다른 특징은 Key를 통해 암호화된 값을 Config에 등록할 수 있으며 

해당 Key를 통해 복호화 하여 Config값을 가져올 수 있다는 점입니다.

## How to use

### 암호화를 위한 Key 생성하기
암호화를 위한 Key는 아무거나 될 수 없습니다.

Key는 반드시 32 url-safe base64-encoded 바이트 형태의 Key여야 합니다.

cryptography 라이브러리를 사용하여 키를 생성해보겠습니다.

```Python
from cryptography.fernet import Fernet

key = Fernet.generate_key()
print key
```
- 결과
```Bash
2N_Ezp2xa5_p58wsESIPLGYImy1D1ACD2SLFCvX3wZo=
```
출력되는 Key는 매번 달라집니다.

### 암호화된 Config 만들기
1. Import SecureConfig
```Python
from secureconfig import SecureConfig
```

2. SecureConfig 객체 생성
```Python
KEYSTRING = '2N_Ezp2xa5_p58wsESIPLGYImy1D1ACD2SLFCvX3wZo='
config_obj = SecureConfig.from_key(KEYSTRING)
```

3. SecureConfig 객체에 Config값 입력
```Python
config_obj.add_section('family')
config_obj.set('family', 'grandma', 'Kay')
config_obj.set('family', 'granddad', 'John')
```

4. 암호화된 config 저장
```Python
fh = open('example.enc', 'w')
config_obj.write(fh)
fh.close()
```

### 암호화된 Config 불러오기
1. 객체생성 및 암호화된 Config 불러오기
```Python
from secureconfig import SecureConfig

KEYSTRING = '2N_Ezp2xa5_p58wsESIPLGYImy1D1ACD2SLFCvX3wZo='
config_obj_loaded = SecureConfig.from_key(KEYSTRING, filepath='example.enc')
```

2. Config 값 읽기
```Python
for member in config_obj_loaded.options('family'):
    print member + ": " + config_obj_loaded.get('family', member)
```

- 출력된 결과

```Bash
granddad: John
grandma: Kay
```

## Prerequisites(C library)
- libffi-dev
- libssl-dev

## Requirements(Python library)
- cryptography
- configparser
- cffi
- six
- pycparser
