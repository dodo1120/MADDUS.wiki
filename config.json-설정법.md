# 콘피그 내용
`{
        "up": {
            "type": "hotkey",
            "firstkey": "ctrl",
            "secondkey": "c"
            },
        "down": {
            "type": "press",
            "firstkey": "F6",
            "secondkey": "none"
            },
        "log": "true"
        }`

- up은 마우스 왼쪽에 있는 위로 가기 키이며, down은 마우스 왼쪽에 있는 내려가기 키입니다.

# 콘피그 수정
***
타입은 각각 hotkey, press로 나뉩니다.
- hotkey: 첫번째 키와 두번째 키를 동시에 누릅니다.
- press : 첫번째 키만 누릅니다.

**예) ctrl+v를 하고싶으시다면, hotkey를 사용하시고, ESC를 등록하고 싶으시다면 press를 사용합니다.**
***

***
- type이 press의 경우 firstkey만 입력됩니다.
- type이 hotkey인 경우 firstkey와 secondkey 동시에 입력됩니다.
***