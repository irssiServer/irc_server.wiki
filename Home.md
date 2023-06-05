- [과제 요약](https://github.com/yugd1211/irc_server/wiki/%EA%B3%BC%EC%A0%9C-%EC%9A%94%EC%95%BD)

# ft_irc
| 프로그램이름 | ircserv |
| --- | --- |
| 파일 | Makefile, *.{h, hpp}, *.cpp, *.tpp, *.ipp |
| 매개변수 | port: 수신 포트<br>password: 연결 비밀번호<br>예시) ./ircserv <port> <password> |
| 사용가능한 외부 함수 | Everything in C++ 98.<br>socket, setsockopt, getsockname, getprotobyname,<br>gethostbyname, getaddrinfo, freeaddrinfo, bind,<br>connect, listen, accept, htons, htonl, ntohs,<br>ntohl, inet_addr, inet_ntoa, send, recv, signal,<br>lseek, fstat, fcntl, poll (or select(), kqueue(), or epoll()) |

클라이언트를 개발해서는 안 됩니다.  
서버 간 통신을 처리해서는 안 됩니다.  
port: 포트: IRC 서버가 들어오는 IRC 연결을 수신 대기할 포트 번호입니다.  
password: 연결 비밀번호입니다. 서버에 연결을 시도하는 모든 IRC 클라이언트가 이 비밀번호를 입력해야 합니다.  
- 서버는 동시에 여러 클라이언트를 처리할 수 있어야 하며 중단되지 않아야 합니다.
- Forking은 허용되지 않습니다. 모든 I/O 작업은 차단되지 않아야 합니다.
- 이러한 모든 작업(읽기, 쓰기뿐만 아니라 듣기 등)을 처리하는 데는 하나의 poll()(또는 이에 상응하는 함수)만 사용할 수 있습니다.
- 클라이언트와 서버 간의 통신은 TCP/IP(v4 또는 v6)를 통해 이루어져야 합니다
- 참조 클라이언트를 서버에서 사용하는 것은 공식 IRC 서버에서 사용하는 것과 비슷해야 합니다. 하지만 다음 기능만 구현하면 됩니다:
    - 참조 클라이언트를 사용하여 인증, 닉네임, 사용자 아이디 설정, 채널 참여, 비공개 메시지 송수신 등의 기능을 사용할 수 있어야 합니다.
    - 한 클라이언트에서 채널로 보내는 모든 메시지는 채널에 참여한 다른 모든 클라이언트에게 전달되어야 합니다.
    - 운영자와 일반 사용자가 있어야 합니다.
    - 그런 다음 운영자 전용 명령을 구현해야 합니다

### 채널(채팅방)

채널의 모든 클라이언트는 해당 채널로 주소가 지정된 모든 메시지를 수신합니다. 
채널은 첫 번째 클라이언트가 채널에 가입할 때 암시적으로 생성되고 마지막 클라이언트가 채널을 떠날 때 사라진다. 
채널이 존재하는 동안 모든 클라이언트는 채널 이름을 사용하여 채널을 참조할 수 있습니다. '채널 소유권' 개념을 지원하는 네트워크는 연결된 클라이언트가 없는 동안 어떤 방식으로든 특정 채널을 유지할 수 있습니다.

한 유저가 채널을 여러개 가입할 수 있다(유저가 현재 다른 채널에서 활동하고 있어도 일반적으로 서버에서는 메시지를 보낸다(이때 어떻게 처리하냐는 클라이언트의 몫)).

1. 이벤트 감지
2. 메세지가 irc 프로토콜에 맞는 형식인지 확인후 파싱
3. 해당 명령어와 파라미터로 함수 실행

kqueue를 통해 이벤트 감지 →
1. 처음 들어오는 클라이언트는 소켓 연결  
2. 다회차일 시 메시지 파싱

<details>
<summary>
<h2>명령어</h2>
</summary>

### 전체 명령어 리스트

- *[Connection Messages](https://modern.ircdocs.horse/#connection-messages)*
    - *[CAP message](https://modern.ircdocs.horse/#cap-message)*
    - *[AUTHENTICATE message](https://modern.ircdocs.horse/#authenticate-message)*
    - *[PASS message](https://modern.ircdocs.horse/#pass-message)*
    - *[NICK message](https://modern.ircdocs.horse/#nick-message)*
    - *[USER message](https://modern.ircdocs.horse/#user-message)*
    - *[PING message](https://modern.ircdocs.horse/#ping-message)*
    - *[PONG message](https://modern.ircdocs.horse/#pong-message)*
    - *[OPER message](https://modern.ircdocs.horse/#oper-message)*
    - *[QUIT message](https://modern.ircdocs.horse/#quit-message)*
    - *[ERROR message](https://modern.ircdocs.horse/#error-message)*
- *[Channel Operations](https://modern.ircdocs.horse/#channel-operations)*
    - *[JOIN message](https://modern.ircdocs.horse/#join-message)*
    - *[PART message](https://modern.ircdocs.horse/#part-message)*
    - *[TOPIC message](https://modern.ircdocs.horse/#topic-message)*
    - *[NAMES message](https://modern.ircdocs.horse/#names-message)*
    - *[LIST message](https://modern.ircdocs.horse/#list-message)*
    - *[INVITE message](https://modern.ircdocs.horse/#invite-message)*
        - *[Invite list](https://modern.ircdocs.horse/#invite-list)*
    - *[KICK message](https://modern.ircdocs.horse/#kick-message)*
- *[Server Queries and Commands](https://modern.ircdocs.horse/#server-queries-and-commands)*
    - *[MOTD message](https://modern.ircdocs.horse/#motd-message)*
    - *[VERSION Message](https://modern.ircdocs.horse/#version-message)*
    - *[ADMIN message](https://modern.ircdocs.horse/#admin-message)*
    - *[CONNECT message](https://modern.ircdocs.horse/#connect-message)*
    - *[LUSERS message](https://modern.ircdocs.horse/#lusers-message)*
    - *[TIME message](https://modern.ircdocs.horse/#time-message)*
    - *[STATS message](https://modern.ircdocs.horse/#stats-message)*
    - *[HELP message](https://modern.ircdocs.horse/#help-message)*
    - *[INFO message](https://modern.ircdocs.horse/#info-message)*
    - *[MODE message](https://modern.ircdocs.horse/#mode-message)*
        - *[User mode](https://modern.ircdocs.horse/#user-mode)*
        - *[Channel mode](https://modern.ircdocs.horse/#channel-mode)*
- *[Sending Messages](https://modern.ircdocs.horse/#sending-messages)*
    - *[PRIVMSG message](https://modern.ircdocs.horse/#privmsg-message)*
    - *[NOTICE message](https://modern.ircdocs.horse/#notice-message)*
- *[User-Based Queries](https://modern.ircdocs.horse/#user-based-queries)*
    - *[WHO message](https://modern.ircdocs.horse/#who-message)*
        - *[Examples](https://modern.ircdocs.horse/#examples)*
    - *[WHOIS message](https://modern.ircdocs.horse/#whois-message)*
    - *[WHOWAS message](https://modern.ircdocs.horse/#whowas-message)*
- *[Operator Messages](https://modern.ircdocs.horse/#operator-messages)*
    - *[KILL message](https://modern.ircdocs.horse/#kill-message)*
    - *[REHASH message](https://modern.ircdocs.horse/#rehash-message)*
    - *[RESTART message](https://modern.ircdocs.horse/#restart-message)*
    - *[SQUIT message](https://modern.ircdocs.horse/#squit-message)*
- *[Optional Messages](https://modern.ircdocs.horse/#optional-messages)*
    - *[AWAY message](https://modern.ircdocs.horse/#away-message)*
    - *[LINKS message](https://modern.ircdocs.horse/#links-message)*
    - *[USERHOST message](https://modern.ircdocs.horse/#userhost-message)*
    - *[WALLOPS message](https://modern.ircdocs.horse/#wallops-message)*

### 구현할 명령어 리스트

- *[CAP message](https://modern.ircdocs.horse/#cap-message)*
- *[AUTHENTICATE message](https://modern.ircdocs.horse/#authenticate-message)*
- *[PASS message](https://modern.ircdocs.horse/#pass-message)*
- *[NICK message](https://modern.ircdocs.horse/#nick-message)*
- *[USER message](https://modern.ircdocs.horse/#user-message)*
- *[PING message](https://modern.ircdocs.horse/#ping-message)*
- *[PONG message](https://modern.ircdocs.horse/#pong-message)*
- *[OPER message](https://modern.ircdocs.horse/#oper-message)*
- *[QUIT message](https://modern.ircdocs.horse/#quit-message)*
- *[ERROR message](https://modern.ircdocs.horse/#error-message)*
- *[WHO message](https://modern.ircdocs.horse/#who-message)*

- *[JOIN message](https://modern.ircdocs.horse/#join-message)*
- *[TOPIC message](https://modern.ircdocs.horse/#topic-message)*
- *[NAMES message](https://modern.ircdocs.horse/#names-message)*
- *[LIST message](https://modern.ircdocs.horse/#list-message)*
- *[INVITE message](https://modern.ircdocs.horse/#invite-message)*
    - *[Invite list](https://modern.ircdocs.horse/#invite-list)*
- *[KICK message](https://modern.ircdocs.horse/#kick-message)*
- *[MODE message](https://modern.ircdocs.horse/#mode-message)*
    - *[User mode](https://modern.ircdocs.horse/#user-mode)*
    - *[Channel mode](https://modern.ircdocs.horse/#channel-mode)*

</details>

<details>
<summary>
<h2>클래스</h2>
</summary>

### user, channel 매니저

채널 생성과 파괴, 유저 생성과 파괴, 유저의 채널 가입등 전반적인 관리 업무 담당  

### Kqueue 이벤트 관리자

kqueue에 들어오는 이벤트 관리  
첫접속시 연결, 메시지를 프로토콜 매니저에 검수  

### IRC 프로토콜 매니저

내부 변수와 메서드를 static으로 구현  
irc 메세지를 구현 (CAP, JOIN, PING, PONG..)  
메시지의 작성과 메시지의 검수  

### 채널

Id : 고유 식별번호  
유저가 접근하면 포인터로 리스트들을 보유, 채팅은 해당 유저들에게 모두 전달  

### 유저  

Id : 고유 식별번호  
자신이 속해있는 채널을 포인터로 보유(리스트로 목록으로 소유)  
ConnectChannel(Channel) 채널에 접속하는 명령어  
UnConnectChannel(Channel) 채널에서 나가는 명령어  

</details>

<details>
<summary>
<h3> 메시지의 형식 </h3>
</summary>

`['@' <tags> SPACE] [':' <source> SPACE] <command> <parameters> <crlf>`

1. tags : ‘@’ 로 시작하며 ‘;’ 로 구분한다. 메타데이터를 전송하는데 사용되며 메시지의 내용과 직접적인 관련이 없지만, 메시지를 해석하고 처리하는데 도움이 될 수 있는 추가 정보를 제공한다
(그냥 @로 시작하면 태그로 치부하고 무시해도 될듯함).
2. source : ‘:’로 시작하며 메시지를 출처 (server, username, nickname 등 누가 보냈는지를 나타냄) 닉네임!유저네임@호스트명 으로 이루어져있다. (ex :gyyu!gyyu@127.0.0.1)
3. command : 행동할 명령어와 혹은 3자리 숫자로 나타낸다(JOIN, LIST.., 401, 315, 001)
클라이언트에서 서버로 메시지를 작성할때는 알파벳 명령어로 보내고,
서버에서 클라이언트에 메시지를 작성할때도 대부분은 알파벳을 쓰고, 가끔 숫자코드를 쓴다.
4. parameters : command의 인자로 쓰임 보통 space를 기준으로 구분하는데 파라미터의 시작을 ‘:’ 로 시작하면 space가 있어도 모두 하나의 파라미터로 받아드린다.
(ex a b c = “a”, “b”, “c” 를 3개의 인자로 인식)
(ex :a b c = “a b c”로 하나의 인자로 인식)
5. crlf : 끝을 의미 마지막에 꼭 넣어줘야한다.
</details>

- 512바이트 이상을 보내도 처리해야 된다(보통 510바이트까지 자르고 뒤에 crlf를 붙임).  

두 가지 와일드카드 문자가 사용가능하다  

- `*`: 이 문자는 `여러개`의 임의의 문자와 일치하다. 예를 들어, `***!user@host**`는 모든 닉네임을 가진 사용자 중에서 사용자 이름이 'user'이고 호스트 이름이 'host'인 사용자와 일치하다.
- **`?`**: 이 문자는 `하나`의 임의의 문자와 일치하다. 예를 들어, **`nick?`**는 'nick1', 'nick2' 등과 같이 'nick' 다음에 임의의 한 문자가 오는 모든 닉네임과 일치.  
    a*b = a1b, a1234567b 등 중간에 몇개의 문자가 있어도 상관이없다.  
    a?b = a1b, acb, a2b 와 같이 ? 당 하나의 임의의 문자만 가능하고 a123b는 일치하지 않는다. 만약 a123b를 일치하게 하고 싶다면 a???b가 되야 한다.  