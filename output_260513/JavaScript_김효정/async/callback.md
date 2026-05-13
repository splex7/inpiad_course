# 비동기 작업 처리하기 - callback

## 한줄 요약
함수를 나중에 실행하기 위해 다른 함수에 전달하는 것

## 개념 
자바스크립트에서는 함수도 값처럼 다룰 수 있다.

그래서 함수의 인자로 함수를 전달할 수 있는데,
이렇게 전달되어 나중에 실행되는 함수를 callback 함수라고 한다.

## 왜 사용하는가 
* 특정 시점에 원하는 동작을 실행하기 위해
* 반복/흐름 로직을 재사용하기 위해
* 상황에 따라 동작을 바꾸기 위해

## 비동기 예제 코드 
```js
function add (a, b){
    setTimeout(() => {
        const sum = a + b;
        console.log(sum);
    }, 3000);
}

add(1, 2);
```

## 비동기에서 callback이 필요한 이유
나중에 완료되는 작업의 결과를 그 시점에 사용하기 위해서

## callback 예제 코드 
에러 발생 : sum은 setTimeout 내부에서만 존재하는 변수이기 때문에
```js
function add(a, b){
    setTimeout(() => {
        const sum = a + b;
    }, 3000);

    console.log(sum);
}

add(1, 2);
```


```js
function add2 (a, b, callback) {
    setTimeout(() => {
        const sum = a + b;
        callback(sum);
    }, 3000);
}

add2(1, 2, (value) => {
    console.log(value); // 3
});
```

## 헷갈렸던 부분
왜 callback(sum); 으로 값을 전달해야 하는지 이해가 안되었다.

## 이유
sum 변수는 setTimeout 내부에서 3초 뒤에 생성된다.
즉, add2 함수가 실행되는 순간에는 아직 sum이 존재하지 않는다.

실행 흐름 :
1. add2 실행
2. setTimeout 실행 예약
3. add2 함수 종료
4. 3초 뒤 내부코드 실행 : 
   - sum 생성
   - callback(sum) 실행
5. console.log(value)

## callback이 하는 역할

```js
callback(sum);
```

의 의미는

```txt
"sum 값이 준비됐으니 이제 사용해도 된다"
```
즉 **callback은 비동기 작업이 끝난 뒤 결과값을 전달하기 위한 함수**이다.

## 내가 이해한 방식

동기 코드에서는 값이 바로 생성되기 때문에 return으로 쉽게 값을 꺼낼 수 있다.

하지만 비동기에서는 값이 나중에 생성되므로 callback을 통해 값을 전달해야 한다.