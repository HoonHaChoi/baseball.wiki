### Base URI
- http://15.164.68.136:8080
- 추후 포트번호 변경예정(8080 -> 80)

### WS API
- Connect: ws://15.164.68.136:8080/ws/join
- Join: {"type":"join", "gameId":1, "teamId":2}
- Out: {"type":"join", "gameId":1, "teamId":2}
- Occupy: {"type":"occupy", "gameId":1, "teamId":2}
- Pitch: {"type":"pitch", "gameId":1, "teamId":2}


### HTTP API docs
- https://documenter.getpostman.com/view/15631888/TzRNGAcT

### HTTP API 작업 현황
- (Done) 게임목록 조회

- (Done) 특정 게임 조회

- (Done) 특정 팀 선점

- (Done) 특정 게임 현황 조회

- (In Progress) pitch 결과 조회

### WS API 작업 현황

- (Done) 특정 팀 선점

- (In Progress) pitch 결과 조회