## JSON parser

### 요구사항
- [ ] Server 환경 구성
   - Express 를 설치하고 로컬서버환경을 구성한다.
- [ ] JavaScript
   - [ ] Webpack, babel을 직접 구성한다. (기존 구성 재활용)
   - [ ] 객체지향, 함수형 상관 없음.
   - [ ] 하나의 커다란 함수(객체)로 만들지 않고 모듈을 나눈다.
   - [x] 추천 : Tokenizer 모듈, Lexer 모듈, Parser 모듈로 나눈다.
   - [ ] TypeScript를 babel에 연동하고, 부분적으로 적용해본다.
- [ ] 팀협력
   - [ ] 페어프로그래밍으로 설계/구현을 같이 한다.
   - [x] 초반에 충분한 설계 과정을 논의하고 프로토타이핑등을 거친다

### 구성
- JSON data : [123,['a',true,[123]]]
- tokenizer
  - queue : [ [, 123, ",", [, "a", ",", true, "[", 123, ], ], ] ]
- lexer
  - [{type: separator, value : [ }, { type: number, value: 123}, { type:separator, value : , }, ... ]
- parser
```
{
  "type": "array",
  "child": [
    {
      "value": 123,
      "type": "number"
    },
    {
      "type": "array",
      "child": [
       ...
```


  