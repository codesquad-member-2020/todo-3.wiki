## Aspect Oriented Programming(AOP)
![image](https://user-images.githubusercontent.com/53131108/79138733-fc31cf80-7def-11ea-8555-c70e4d490ba6.png)

## 인프라 로직이란?
- 데이터에 대한 저장, 변경은 하지 않으면서 성능을 높이고, 보안을 강화하기 위해 처리해야 하는 로직을 의미한다.
- 대표적인 인프라 로직으로 권한 로직, DB 트랜잭션 로직, 데이터 캐싱, 로깅, 성능 측정과 같은 로직을 들 수 있다.

## 인프라 로직의 특징
- 인프라 로직은 프로그래밍 모든 영역에 걸쳐 등장
- 많은 중복 코드를 양산
- 코드 가독성을 떨어트리고, 유지보수를 어렵게 한다.
- 따라서 AOP를 활용해 인프라 로직의 중복을 제거함으로써 비즈니스 로직에 집중할 수 있다.

## ToDo Project
### 1.
- Token 발행 요청 시 RequestBody Ex)
```
{
	"userId" : "mochaID"
}
```

- Token이 정상적으로 발행 될 시 Response Ex)
```
{
    "responseMessage": "Login is Success",
    "responseData": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VySW5mbyIsImV4cCI6MTU4NjcwNzgzMTEyMiwidXNlck5hbWUiOiJtb2NoYSIsInVzZXJJZCI6Im1vY2hhSUQifQ.zdieZjYrU2VYKU_xdoLQ64crSStMJBIMCFaMPjXYpUY"
}
```

### 2.
- 각 userId에 따른 JWT를 이용하여 token을 부여한다.
- 우리 프로젝트는 로그인에 대한 요구사항은 없으므로 FrontEnd와 iOS에서 userId를 정해서 요청

- FrontEnd와 iOS쪽에선 이 token을 header에 담아서 api를 호출 하게 된다.
- Token이 비어있으면 api를 호출해도 원하는 결과를 받지 못한다.
![image](https://user-images.githubusercontent.com/53131108/79140438-f5f12280-7df2-11ea-85c6-00c31495c0ca.png)
*Fig. 1: Token not existed*

### 3.
- api를 호출 하게 되면 AOP에서 먼저 header에서 token이 비어있는지 체크 -> 비었다면 controller 호출 X
- token이 유효한지 검사 -> 유효하다면 controller를 호출

![image](https://user-images.githubusercontent.com/53131108/79140504-10c39700-7df3-11ea-8f2e-9cf3a27659e2.png)
*Fig. 2: Token existed*


### 코드
```
public class LoginInterceptor extends HandlerInterceptorAdapter {

    private String TOKEN_KEY_IN_HEADER = "token";
```
- FrontEnd와 iOS에서 Header에 담아 보내는 "token" : "token_key"
```
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String givenToken = request.getHeader(TOKEN_KEY_IN_HEADER);

        if(givenToken == null){
            log.debug("There is no token");
            return false;
        }

        JwtTokenDecode jwtTokenDecode = new JwtTokenDecode();

        return jwtTokenDecode.checkJwt(givenToken);
    }
```
- request의 getHeader() 메소드를 사용하여 FrontEnd와 iOS에서 담아준 token을 받아온다.
- token이 비어있으면 false를 반환 하여 preHandle에서 요청이 끝난다.
- token이 들어있으면 JwtTokenDecode를 이용하여 token을 검증한다.