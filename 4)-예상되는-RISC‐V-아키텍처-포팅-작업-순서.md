1. **RISC-V 환경에서 빌드가 성공할 수 있도록 하기**
    - `./configure` 와 `make` 명령어 실행 시 빌드가 완료되어 기능의 정상 동작까지는 보장하지 못하더라도 uftrace 코드를 실행해볼 수 있는 환경을 구축하는 것이 첫 목표
    
2. **RISC-V의 mcount.S에서 _mcount 또는 mcount 어셈블리 코드 구현하기**
    - `mcount.S`의 `_mcount` 또는 `mcount` 어셈블리 코드를 구현하는 것이 목표
    - 정상적으로 구현이 되었는지 테스트까지 진행 필요
    
3. **RISC-V의 mcount.S에서 c언어로 된 mcount_entry 함수를 호출하였을 때 함수가 잘 호출되는지 확인 필요**
    - `libmcount/mcount.c` 파일의 `int mcount_entry(…)` 함수가 `mcount.S`에서 호출되고, `mcount_entry` 함수 내부에서 넘겨받은 인자가 정상적으로 나오는지 확인하는 것이 목표
    - `mcount_entry` 함수의 인자인 `struct mcount_regs *` 와 `parent_loc`를 채워넣는 코드를 어셈블리어 코드에서 작성
        - 정상적으로 인자를 스택에 쌓았다면 stack pointer에 담긴 주소를 `struct mcount_regs *`로 넘기면 되고, `parent_loc` 또한 return address의 주소 값을 넘기는 구조로 되어있음
        
4. **RISC-V의 mcount.S에서 c언어로 된 mcount_exit 함수를 호출하였을 때 함수가 잘 호출되는지 확인 필요**
    - 해당 단계는 mcount_exit 함수가 잘 호출되는지 확인하는 부분으로, 이 단계까지 마무리 되면 mcount 함수를 사용한 추적은 성공한 것으로 보임
    
5. **RISC-V의 argument handling을 구현하기 위해 mcount-support.c를 구현하는 단계 (현재 단계)**
    - 해당 단계는 uftrace 실행 시 타겟 프로그램의 함수의 인자 및 리턴 값을 출력할 수 있는 코드를 구현하는 단계
        
        
6. **uftrace의 나머지 기능 포팅 작업 또는 동작 검증 작업 진행**  
    - 해당 단계까지 왔다면, `gcc` 컴파일 시 `-pg` 옵션을 주고 컴파일 한 프로그램을 추적하는 것은 mcount 어셈블리어 코드를 사용하여 가능할 것임
    - 따라서, 이후 작업은 나머지 기능 포팅 또는 동작 검증 작업이 진행되어야 한다.
        - 나머지 기능 포팅 예시
            - Dynamic Tracing (Dynamic.S를 비롯한 코드 구현 필요)
            - …..
        - 동작 검증 작업
            - 기존에 x86_64 등 검증이 완료된 아키텍처에서 정상적으로 동작하였던 기능에 대해 RISC-V 환경에서도 정상적으로 동작하는지 테스트 필요
    - 여기까지 진행이 되었다면 이전까지 식별되지 않았지만 동작을 검증하면서 발견될 문제들이 나올 차례이기 때문에, 이제부터가 진짜 시작 단계이고 중장기적인 기간을 가지고 접근이 필요