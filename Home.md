- [과제 요약](https://github.com/yugd1211/irc_server/wiki/%EA%B3%BC%EC%A0%9C-%EC%9A%94%EC%95%BD)
- [명령어 리스트](https://github.com/yugd1211/irc_server/wiki/%EC%A0%84%EC%B2%B4-%EB%AA%85%EB%A0%B9%EC%96%B4-%EB%A6%AC%EC%8A%A4%ED%8A%B8#:~:text=%EA%B3%BC%EC%A0%9C%20%EC%9A%94%EC%95%BD-,%EC%A0%84%EC%B2%B4%20%EB%AA%85%EB%A0%B9%EC%96%B4%20%EB%A6%AC%EC%8A%A4%ED%8A%B8,-%EB%AA%85%EB%A0%B9%EC%96%B4)
- [클래스](https://github.com/yugd1211/irc_server/wiki/%ED%81%B4%EB%9E%98%EC%8A%A4)
- [메시지의 형식](https://github.com/yugd1211/irc_server/wiki/%EB%A9%94%EC%8B%9C%EC%A7%80%EC%9D%98-%ED%98%95%EC%8B%9D)

- 512바이트 이상을 보내도 처리해야 된다(보통 510바이트까지 자르고 뒤에 crlf를 붙임).  

두 가지 와일드카드 문자가 사용가능하다  

- `*`: 이 문자는 `여러개`의 임의의 문자와 일치하다. 예를 들어, `***!user@host**`는 모든 닉네임을 가진 사용자 중에서 사용자 이름이 'user'이고 호스트 이름이 'host'인 사용자와 일치하다.
- **`?`**: 이 문자는 `하나`의 임의의 문자와 일치하다. 예를 들어, **`nick?`**는 'nick1', 'nick2' 등과 같이 'nick' 다음에 임의의 한 문자가 오는 모든 닉네임과 일치.  
    a*b = a1b, a1234567b 등 중간에 몇개의 문자가 있어도 상관이없다.  
    a?b = a1b, acb, a2b 와 같이 ? 당 하나의 임의의 문자만 가능하고 a123b는 일치하지 않는다. 만약 a123b를 일치하게 하고 싶다면 a???b가 되야 한다.  