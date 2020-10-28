### Controller
router을 의미함.

Controller는 Service들을 호출해서 사용자에게 원하는 정보를 받아온후 res을 호출하여 정보를 제공한다.

Controller는 직접적으로 ORM을 호출하여 사용할 수 없다.

### Middlewares
Controller에 들어가는 정보 (파라미터,쿼리,JSON) 에 대한 검증과

값을 Controller가 원하는 형태의 정보로 가공하여 전달하는 역할

[
```js
ex : 문자열 숫자를 숫자로 가공하는 미들웨어

function stringToInteger(req,res,next){
  let stringInt = req.query.data;
  req.query.data = parseInt(param);
  next();
}
```
,
```js
ex : 검증에 실패하여 res을 보내는 미들웨어

function failure(req,res,next){
  if(검증에 실패했음){
    res.status(400).redirect('/wring');
  }
  next();
}
```
]

검증에 실패하면 res을 호출하는것도 가능하다.

### Service
Controller가 원하는 정보를 만들어 재공하는 역할

Service가 Service를 호출하는것은 가능하다.

Service가 Middlewares나 Controller을 호출하는것은 불가능하다.
