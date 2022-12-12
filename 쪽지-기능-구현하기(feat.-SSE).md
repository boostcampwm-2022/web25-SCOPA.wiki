## 쪽지(message) 기능을 위한 기획

### 쪽지(message) ERD
파트너를 구하기 위해 서비스에 접속한 사용자들에게 더 나은 사용자간에 소통 기능을 제공하기 위해서 쪽지 기능을 구현하기로 했습니다.

쪽지는 기본적으로 1대1로 주고 받는 기능이기 때문에, 쪽지를 주고받기 위한 대화방 1개당 1개의 document가 필요하다고 생각했습니다.

```tsx
// message 쪽지 내역 (ex. A와 B의 채팅 내역 document)

{
  _id: ObjectId(),
  participants: 'ObjectId(A).toString(),ObjectId(B).toString()',
  createdAt,
  updatedAt,
  contents: [
     {
       from: ObjectId(A).toString(),
       createdAt: Date
       content: '내용1',
     },
     {
       from: ObjectId(B).toString(),
       createdAt: Date
       content: '내용2',
     },
     {
       from: ObjectId(B).toString(),
       createdAt: Date
       content: '내용3',
     }
  ],
}
```
- participants
  - A가 B에게 쪽지를 보내는 요청을 했을 때, A와 B의 방이 어떤 것인지 조회하기 위한 값입니다.
  - 값이 저장되기 이전에 sort([A,B]) 과정을 거쳐서 정렬한 순서대로 문자열을 만들고, `,`문자로 구분자를 추가해서 저장합니다.
- updatedAt
  - 데이터가 update 된 시간입니다.
  - 사용자가 처음 접속했을 때, 확인 안한 쪽지가 있는지 확인하는 용도로 쓰입니다.
- Content
  - from : A와 B의 대화방이라고 한다면, 누가 보낸 쪽지인지를 확인하기 위한 값입니다.
  - createdAt : 쪽지가 보내진 시간을 표시하기 위한 값입니다.
  - content : 쪽지 내용입니다.

### User 컬렉션
쪽지 기능이 추가됨으로써, User 컬렉션에도 변화가 생겼습니다. 각 사용자가 누구와 쪽지를 주고받고 있었는지를 알 필요가 있습니다.

message 컬렉션에서 본인을 제외한 모든 사용자와의 participants로 정렬해서 누구와 쪽지를 주고받고 있었는지 매번 조회할 수는 없었기 때문에, 각 사용자가 본인이 누구와의 대화방이 만들어졌었는지 그 정보를 가지고 있을 필요가 있다고 생각했습니다. 따라서 user 컬렉션에 해당 데이터를 추가하기로 했습니다.

```tsx
// user 컬렉션에 추가되는 내용 (ex. userB)

{
  ... 생략 ..
  messageInfos: [
    {
      with: ObjectId(A).toString(),
      lastCheckTime : Date
    },
    {
      with: ObjectId(C).toString(),
      lastCheckTime : Date
    },
  ],
  lastPageConnectTime : Date
}
```
- messageInfos : 사용자가 누구와 쪽지를 주고받고 있는지 내역을 구성하기 위한 값입니다.
- lastCheckTime
   - 각 쪽지 내역에 마지막으로 접속한 시간을 확인하여, 사용자마다 확인하지 않은 메시지가 있으면 시간을 비교해서 알려주기 위한 값입니다. 
- lastPageConnectTime
   - 쪽지 내역 페이지에 마지막으로 접속한 시간으로, 쪽지 내역 페이지가 unmount 되는 순간을 기준으로 합니다.(만약 불가능한 경우, mount 되는 순간을 기준으로 합니다.)
   - NavBar 에 새로운 쪽지가 왔는지를 알려주기 위해서, 마지막 메시지가 보내진 시간과 비교하기 위한 값입니다.

## SSE(Server-Side Events)
쪽지 기능이라고 하기 위해서는 기본적으로 클라이언트 A에서 클라이언트 B로 어떤 데이터를 보내고자 할 때, A가 보낸 데이터를 B가 받아야 됩니다. 즉, A가 요청을 보내고 B가 응답을 받는 것 입니다.

하지만 일반적인 HTTP의 작동 방식은 요청을 보낸 클라이언트에게 응답을 보내는 것입니다. 따라서 A가 서버에 요청을 보냈어도 B에게 응답할 수 있는 무언가가 서버와 B 사이에 연결되어 있어야 합니다. 이러한 동작을 위해서 polling, server-sent events, websocket 과 같은 방법이 있습니다. 이 중에서 저희는 server-sent events 를 이용하기로 했습니다.

### SSE를 고른 이유
- 구현하는 방법이 비교적 간편합니다.
- HTTP 프로토콜과 동일한 프로토콜을 사용합니다.
- 새로운 쪽지가 왔을 경우에, 알림을 포함한 새로운 쪽지 내용만 클라이언트가 서버로부터 받으면 되는 상황이기 때문에 양방향 연결이 꼭 필요하지 않습니다.
- Long polling 은 성능 저하의 가능성이 존재하고, Long polling 의 작동 방식의 특성 상 클라이언트의 다음 요청이 있을 때까지 서버가 응답할 수 없습니다. [참조 링크](https://www.turtle-techies.com/long-polling-vs-server-sent-events)

이러한 이유로 SSE 를 이용하여 쪽지 기능 및 알람 기능을 구현하기로 했습니다.

### NestJS에서 SSE 사용하기
NestJS에서 SSE를 사용하는 방법은 굉장히 간단했습니다. 사용하는 방법은 [NestJS 공식 문서](https://docs.nestjs.com/techniques/server-sent-events)를 참고했습니다.

공식 문서에서 사용된 방법은 `interval`을 이용하여 주기적으로 연결되어있는 클라이언트에게 데이터를 보내는 예제였습니다. 하지만 저희는 주기적으로 클라이언트에게 이벤트를 전송하는 것이 아닌, A 사용자에게 새로운 쪽지를 보내는 것이 요청됐을 때만 A 사용자에게 이벤트를 전송하기를 원했습니다. 따라서, rxjs 의 `fromEvent`를 이용하기로 했습니다.
