### Base URI
- http://15.164.68.136:8080
- ws://15.164.68.136:8080
- 추후 포트번호 변경예정(8080 -> 80)

### HTTP API docs
- https://documenter.getpostman.com/view/15631888/TzRNGAcT

### WS API
1. Connect: ws://15.164.68.136:8080/ws/join
2. Join
- request: {"type":"join", "gameId":1, "teamId":2}
- response: "join game"
3. Out
- request: {"type":"join", "gameId":1, "teamId":2}
- response: "out game"
4. Occupy
- request: {"type":"occupy", "gameId":1, "teamId":2}
- response: {"result":"fail"} or {"result":"success"}
5. Pitch: 
- request: {"type":"pitch", "gameId":1, "teamId":2}
- response: {"result":"ball"} or {"result":"strike"} or {"result":"hit"}

### HTTP API 작업 현황
- (In Progress) 선수명단/스코어 상세 조회

- (Done) 게임목록 조회

- (Done) 특정 게임 조회

- (Done) 특정 팀 선점

- (Done) 특정 게임 현황 조회

- (Done) pitch 결과 조회

### WS API 작업 현황

- (Done) 특정 팀 선점

- (Done) pitch 결과 조회