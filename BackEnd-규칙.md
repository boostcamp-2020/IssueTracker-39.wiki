### Controller
router을 의미함.
Controller는 Service들을 호출해서 사용자에게 원하는 정보를 받아온후.
res을 호출하여 정보를 제공한다.
Controller는 직접적으로 ORM을 호출하여 사용할 수 없다.

### Middlewares
Controller에 들어가는 정보 (파라미터,쿼리,JSON) 에 대한 검증과
값을 적절히 변경해서 옳바른 정보로 가공하여 Controller에게 전달하는 역할
검증에 실패하면 res을 호출하는것도 가능하다.

### Service
매개변수를 바탕으로 원하는 정보를 재가공 하는 역할
Service가 Service를 호출하는것은 가능하다.
Service가 Middlewares나 Controller을 호출하는것은 불가능하다.
