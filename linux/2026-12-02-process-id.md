# Linux에서 프로세스 ID 확인하기

## 겪은 문제
`ps -p "busy_pid" -o pid,args`를 실행했더니 PID 형식 오류가 났다.

## 해결
`"busy_pid"`는 글자 그대로 전달된다. `"$busy_pid"`로 쓰면 변수에 저장된 PID가 전달된다.

```bash
ps -p "$busy_pid" -o pid,args
```

## 오늘 배운 것
`busy_pid=$!`는 가장 최근에 백그라운드로 실행한 작업의 PID를 `busy_pid`에 저장한다.
