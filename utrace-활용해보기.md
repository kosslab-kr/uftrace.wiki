> hostname에 오타가 있는데, 중요한 부분이 아니니깐 무시하세요.
> 

# 어디서 부터 접근해야 할까?

- uftrace 좋다는 건 알겠는데, 도대체 이걸로 뭘 어떻게 하라는 거지?
- PR하고 싶은데, 뭔지도 모르겠다.
- 소스는 어디서부터 보라는거야?
- 일단 테스트는 돌릴 수 있자나?

# 일단 써보자

## record

> 여기서 a.out은 회사 소스 컴파일해서 돌려본 것으로 a.out은 가상임
> 

```bash
> uftrace record -la a.out

# -la 붙이면 library따라가면서 arguments도 보여준다니깐 -la를 붙여서 해보자.
-l, --nest-libcall         Show nested library calls
-a, --auto-args            Show arguments and return value of known functions
```

## report(tui 활용)

tui활용해서 ‘l’로 따라가 보니 깐 말도 안되는 곳에서 너무 오래 걸린다.(1초 이상 걸린다. ㄷㄷ)

‘l’은 아래와 같다.

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/62a09415-42a4-4a6a-8645-37dd24abb2e3)

- getaddrinfo() 함수에서 말도 안되게 느리다.

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/53c833dc-3c71-46a9-bef7-dea3b8c9c94f)

# 테스트 코드 짜보자.

- 예제 소스
    - 참고로 getaddrinfo는 hostname으로 ip를 찾아내는 함수임

[[C에서 getaddrinfo 함수 사용](https://www.delftstack.com/ko/howto/c/getaddrinfo-in-c/)](https://www.delftstack.com/ko/howto/c/getaddrinfo-in-c/)

- 위 예제를 활용해서 uftrace로 확인했더니 뭐지 엄청 빠르다.
    
    ```bash
    > uftrace -la a.out localhost
    ```
    

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/b6ab49c0-e953-4d07-91fd-1d46676820f9)

# 문제가 되는 프로그램을 다시 실행해보자.

## 필터 기능 활용해보자(time)

- 1초 이상 걸렸으니 깐 이놈만 보자.

```bash
# 1초 이상 걸린놈만 확인
> uftrace -la -t 1s a.out
```

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/b3297100-fbf5-4a13-be60-41602b393c83)

- 어? host_name이 이상하다?
    - 어디서 나온 값일까?

```bash
> hostname
ubuntu2204
```

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/bac5ccc6-a8bc-4f9a-bf09-70f2c44e5d6a)

# 다시 테스트 프로그램에서 확인해보자

```bash
> uftrace -la a.out ubuntu2204
```

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/85b53e21-f10a-409a-ab51-b8cc91e49f59)

- 어 getaddrinfo() 함수가 느린 게 아니다.
    - hostname이 문제다.
    - hostname은 어디서 찾을까?
    - “localhost”는 왜 빠르지?

## /etc/hosts 확인하자

```bash
> cat /etc/hosts
```

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/89c5683f-fb90-4949-8159-d5b6411c4a7b)

- localhost는 있는데, ubuntu2204는 없네?
    - ubuntu2204 추가 해보자.
        - root 권한 필요
        
        ```bash
        > sudo vi /etc/hosts
        127.0.0.1 ubuntu2022 << 추가
        ```
        

# 다시 결과 확인하기

- hosts에서 못 찾을 땐 1초 이상 걸리 것이 정상 동작한다.

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/a4c47f8a-508f-4175-8368-4f8a9a288e07)

# 결론

- 어디서 느린지 한눈에 쉽게 보인다.
- argument를 쉽게 볼 수 있다.
    - 디버깅이 쉽다.
- 많이 써보자.