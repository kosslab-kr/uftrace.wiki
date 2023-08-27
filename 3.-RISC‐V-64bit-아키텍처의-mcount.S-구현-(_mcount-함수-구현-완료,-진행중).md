# 1. mcount.s를 구현 및 분석 하기 전 필요한 지식

## 1-1. Stack과 Heap

- Heap은 동적으로 메모리 공간을 할당받을 때 사용되는 영역이기 때문에 런타임 시점(프로그램이 실행되고 있는 중)에 결정되며, Stack은 함수 호출시 주어지는 인자와 지역 변수가 저장되는 영역이기 때문에 컴파일 시점에 결정된다.
- 프로세스 메모리 구조 내부의 Stack은 자료구조에서 배웠던 Stack과 동일하게 동작하며, 다만 위에서 아래로 자란다는 점만 다르다.
    - 예를들어 Push로 데이터를 쌓을 때 **자료구조에서는 메모리를 증가시키며 공간을 확보**해 나갔다면, **프로세스 메모리 구조에서는 메모리를 감소시키며 공간을 확보**해야 한다.
- 아래 그림은 프로세스의 메모리 구조를 나타낸 것으로, 우리가 여기서 봐야할 부분은 위에서 설명한 Stack 과 Heap 영역이다.
    - 이미지 원본 링크 : https://gabrieletolomei.files.wordpress.com/2013/10/program_in_memory2.png

![image](https://github.com/kosslab-kr/uftrace/assets/2568757/55f60489-6af9-4a0e-b432-250b9da77365)

## 1-2. Stack Pointer와 Frame Pointer

- 새로운 함수를 호출한다는 것은 이전 함수의 스택을 보관한채로 새로운 함수의 스택 공간을 확보한다는 것을 의미하기 때문에 **Stack Pointer는 현 시점에서 사용되는 스택이 확보한 공간의 끝 주소를 가리키고 있는 레지스터**를 의미한다.
- 그렇기 때문에 Stack Pointer는 이전 함수의 Stack Pointer를 기억하지 않는데, **함수가 호출될 때 현재 Stack Pointer의 주소를 가지고 있다가 호출된 함수가 반환될 때 Stack Pointer가 돌아갈 위치의 주소를 알려줄 수 있는** 친구가 필요하고 이 역할을 하는 **레지스터가 Frame Pointer**이다.
    - 조금 더 간략하게 말하자면 Frame Pointer는 이전 함수의 Stack Pointer 주소를 가리킨다라고 할 수 있다.
    - 그러나, 코드상에서는 함수 복귀 시 Frame Pointer의 값을 사용해서 Stack Pointer의 값을 재설정 하는 부분은 없는데 Frame Pointer를 저장하고 복원하는 작업은 아마도 검증 목적인 것 같다.
        - 추측하기로는 함수 복귀 시 Stack Pointer가 설정될 위치와 Frame Pointer가 맞는지 검증하고 그렇지 않으면 에러를 출력해 프로그램의 무결성이 훼손되었는지 확인하는게 아닌가 싶은데 이 부분은 조금 더 확인이 필요하다.

## 1-3. Stack Alignment

- Stack Alignment는 CPU가 메모리에 위치한 데이터에 접근하는 시점에 대한 속도 최적화를 위해 사용되는 기법으로, 32bit CPU에서는 4byte 단위로 메모리에 접근하고 64bit CPU에서는 8byte 단위로 메모리에 접근하기 때문에 각 CPU의 메모리 접근 단위의 배수가 되어야 한다는 내용이다.
- 결론적으로, mcount.S와 같이 어셈블리어를 사용해 스택을 저장하거나 복원할 때 각 CPU의 bit에 맞는 정렬 단위를 사용해야 속도 최적화가 된다는 내용이다.

### 1-3-1. Memory Alignment

- Memory Alignment를 설명하는 해당 예제에서는 32bit CPU에서 구조체의 데이터를 접근하는 것을 가지고 설명하고 있는데, 데이터를 정렬하는 것이 왜 속도 최적화와 관련이 있는지를 설명해주는 내용이다.
- 링크 : https://stackoverflow.com/a/381368

### 1-3-2. Stack Alignment

- 결국 프로세스 메모리 구조의 Stack도 메모리 내에 저장되는 데이터의 일부이기 때문에 개념적으로는 Memory Alignment에 해당된다.
- **x86_64 기반의 운영체제들이 16byte Stack Alignment를 하는 이유**는 아래 링크에서 설명되고 있기 때문에 해당 링크를 참조하면 된다.
    - 윈도우를 제외한 대부분의 OS에서 사용되는 x86_64 System V ABI(Application Binary Interface)에서는 Stack Alignmet로 16byte를 요구하는 것으로 보인다.
    - 링크 : https://stackoverflow.com/questions/49391001/why-does-the-x86-64-amd64-system-v-abi-mandate-a-16-byte-stack-alignment
    
- **aarch64 아키텍처에서 16byte Stack Alignment를 하는 이유**는 아래 링크에서 “Shared Stack-Usage Rules”의 마지막 부분에 설명되어 있다.
    - https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/using-the-stack-in-aarch32-and-aarch64
    

## 1-4. Calling Convention (함수 호출 규약)

- 함수 호출 규약은 함수를 호출하는 시점과 반환하는 시점에 calller(함수를 호출하는 함수)와 calllee(다른 함수에 의해 호출되는 함수) 간 함수 인자 전달과, 호출 시 사용된 스택 공간의 정리는 누가 할지를 정해놓은 약속이다.
- 함수 호출 규약을 알아야 하는 이유는 일반적으로 우리가 구현하는 프로그램은 어셈블리어로 다른 함수의 호출 없이 화면 출력부터 모든 기능의 코드를 구현하지 않는 이상 결국 함수를 호출하는 구조이고, 추가적으로 우리가 구현할 mcount.S에서 스택을 저장하고 복원하는 기능을 만들어야 하기 때문이다.
- 함수 호출 규약은 아키텍처 별로 다르지만, 동일한 아키텍처여도 컴파일러에 따라 또 달라지기도 한다.

## 1-5. caller와 callee의 관계에서 mcount 함수가 호출되는 시점

참고: [[risc-v mcount 위치](https://github.com/namhyung/uftrace/issues/1503#issuecomment-1617231479)]

- 테스트용 프로그램의 C언어 코드를 아래와 같이 작성하였고, 코드를 보면 caller에 해당하는 main 함수는 callee에 해당하는 foo 함수를 호출할 때 int 자료형 인자 하나와 char 자료형 인자 하나를 넘겨주게 되어있다.
    
    ```c
    #include <stdio.h>
    
    void foo(int v1, char v2){
    	printf("foo()\n");
    }
    
    int main(void){
    	foo(10, 'c');
    }
    ```
    

- 이때 -pg를 주지 않고 컴파일한 실행파일의 objdump -d 명령어 결과는 아래와 같다.
    - c언어 코드에서 확인한 것과 같이 foo 함수 호출 시 첫 번째 인자에 숫자 10이 들어가고 두 번째 인자는 아스키 코드의 ‘c’에 해당하는 0x63(10진수로 99)가 들어가는 것을 확인할 수 있다.
    
    ```nasm
    0000000000000668 <foo>:
     668:	1101                	addi	sp,sp,-32
     66a:	ec06                	sd	ra,24(sp)
     66c:	e822                	sd	s0,16(sp)
     66e:	1000                	addi	s0,sp,32
     670:	87aa                	mv	a5,a0
     672:	872e                	mv	a4,a1
     674:	fef42623          	  sw	a5,-20(s0)
     678:	87ba                	mv	a5,a4
     67a:	fef405a3          	  sb	a5,-21(s0)
     67e:	00000517          	  auipc	a0,0x0
     682:	04250513          	  addi	a0,a0,66 # 6c0 <_IO_stdin_used+0x8>
     686:	f1bff0ef          	  jal	ra,5a0 <puts@plt>
     68a:	0001                	nop
     68c:	60e2                	ld	ra,24(sp)
     68e:	6442                	ld	s0,16(sp)
     690:	6105                	addi	sp,sp,32
     692:	8082                	ret
    
    0000000000000694 <main>:
     694:	1141                	addi	sp,sp,-16
     696:	e406                	sd	ra,8(sp)
     698:	e022                	sd	s0,0(sp)
     69a:	0800                	addi	s0,sp,16
    
     # 인자 값 설정 후 foo 함수를 호출하는 부분
     **69c:	06300593          	  li	a1,99
     6a0:	4529                	li	a0,10
     6a2:	fc7ff0ef          	  jal	ra,668 <foo>**
    
     6a6:	4781                	li	a5,0
     6a8:	853e                	mv	a0,a5
     6aa:	60a2                	ld	ra,8(sp)
     6ac:	6402                	ld	s0,0(sp)
     6ae:	0141                	addi	sp,sp,16
     6b0:	8082                	ret
    ```
    

# 2. 다른 아키텍처의 mcount.S 파일 분석

- 모든 아키텍처의 어셈블리 명령어를 분석하는 것은 시간이 오래 걸리기 때문에 x86_64 와 aarch64 아키텍처의 mcount.S 파일만 분석을 수행하였다.

## 2-1. [x86_64 아키텍처] mcount.S에 구현된 mcount 함수 분석

### 2-1-1. x86_64아키텍처의 스택 공간 확보 부분

- rsp 레지스터는 x86_64의 Stack Pointer Register이고, $48 앞의 $는 해당 값이 Hex 값을 나타내는 기호이다.
- `sub $48, %rsp` 명령에 의해 Stack Pointer가 가리키는 주소로 부터 0x48만큼 감소시킨다.
    - 0x48만큼 감소시키는 이유는 ……?
    
    ```nasm
    GLOBAL(mcount)
    	.cfi_startproc
    	sub $48, %rsp
    	.cfi_adjust_cfa_offset 48
    
    	......
    ```
    

## 2-2. [aarch64 아키텍처] mcount.S에 구현된 mcount 함수 분석

### 2-2-1. aarch64 아키텍처의 스택 공간 확보 및 Frame Pointer 저장 부분

- stp 어셈블리 명령어는 3번째 인자에 붙은 `!` 여부에 따라 동작 방식이 달라지는데, `!`가 붙었을 때 아래 어셈블리 코드는 아래와 같이 동작한다.
    1. sp(stack pointer 레지스터)의 메모리 주소 위치를 -16Byte만큼 이동 (#-16 부분은 오프셋 값을 의미하는 상수이기 때문에 변경 가능)
    2. 현재 sp 위치에 x29 값을 저장, 현재 sp+0x8 위치에 x30 값을 저장
        - [2-2-1. aarch64 아키텍처의 정수 레지스터 목록](https://github.com/kosslab-kr/uftrace/wiki/1.-RISC%E2%80%90V-64bit-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%9D%98-mcount%E2%80%90arch.h-%EA%B5%AC%ED%98%84#2-2-1-aarch64-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%9D%98-%EC%A0%95%EC%88%98-%EB%A0%88%EC%A7%80%EC%8A%A4%ED%84%B0-%EB%AA%A9%EB%A1%9D) 에서 확인한 그림에 따르면, x29는 Frame Pointer 레지스터이고 x30은 Link Register로 반환 주소를 가지고 있는 레지스터이다.
        - 그러므로, 해당 부분은 Frame Pointer 와 Return Address를 스택에 저장하고, 현재 Stack Pointer의 주소를 Frame Pointer 레지스터에 저장하는 부분이다.
        
    
    ```nasm
    GLOBAL(_mcount)
    	/* setup frame pointer */
    	stp	x29, x30, [sp, #-16]!
    	mov	x29, sp
    
    	......
    ```
    

### 2-2-2. aarch64 아키텍처의 함수 인자 저장 부분

- aarch64 아키텍처의 함수 인자 레지스터 수는 총 8개이기 때문에, 8개의 함수 인자들을 스택에 저장한다.
- stp 어셈블리 명령어는 한번에 2개의 레지스터를 3번째 인자로 주어진 공간에 저장하는 명령어로, 동작 구조는 위에서 설명한 것과 같다.
    - x0, x1부터 저장하지 않는 이유는 스택이 동작하는 구조는 FILO(First In, Last Out) 구조이기 때문이고, 함수가 인자를 스택에서 꺼내갈 때 x0, x1부터 나오게 하기 위해서 제일 마지막에 저장한다. (해당 부분은 참고 링크 찾아서 작성하기)
    
    ```nasm
    	......
    	
    	/* save arguments */
    	stp	x6, x7, [sp, #-16]!
    	stp	x4, x5, [sp, #-16]!
    	stp	x2, x3, [sp, #-16]!
    	stp	x0, x1, [sp, #-16]!
    
    	......
    ```
    

### 2-2-3. aarch64 아키텍처에서 mcount_entry 함수를 호출하는 부분

- mcount_entry 함수를 호출하기 전 함수 호출에 사용될 인자를 설정하는 부분으로, 실질적으로 mcount_entry 함수에서 사용될 인자들을 의미한다.
- 각 어셈블리 코드에 대한 설명은 아래에 주석으로 작성하였다.

```nasm
	......	

	// x29 레지스터에는 현재 sp가 가리키고 있는 주소가 저장되어 있기 때문에,
	// x0 레지스터에 sp의 값을 로드한다.
	ldr	x0, [x29]

        // x0 레지스터에 담긴 주소 값에 0x8을 더해 다시 x0 레지스터에 저장한다.
	add	x0, x0, #8

        // return address 주소를 담고있는 레지스터인 x30의 값을 x1 레지스터에 복사한다.
	mov	x1, x30

        // 현재 stack pointer의 주소를 x2 레지스터에 복사한다.
	mov	x2, sp

        // mcount_entry 함수를 호출한다.
	bl	mcount_entry

	......
```

### 2-2-4. aarch64 아키텍처에서 함수의 인자들을 복원하는 부분

- mcount_entry 함수의 역할은 끝났기 때문에 호출을 위해 사용한 스택 공간을 정리해야 하며, 아래 부분이 해당되는 부분이다.
    
      
    
    ```nasm
    	......
    
    	/* restore arguments */
    	ldp	x0, x1, [sp], #16
    	ldp	x2, x3, [sp], #16
    	ldp	x4, x5, [sp], #16
    	ldp	x6, x7, [sp], #16
    
      ......
    
    	/* restore frame pointer */
    	ldp	x29, x30, [sp], #16
    
    	......
    ```
    

# 3. RISC-V 64bit의 mcount.S 구현

## 3-1. mcount 함수의 이름 확인하기

- 각 아키텍처의 mcount.S 파일을 보면 `GLOBAL(mcount)`, `GLOBAL(*mcount)*`, `GLOBAL(__gnu_mcount_nc)` 와 같이 mcount 함수가 호출되었을 때 사용될 어셈블리 언어의 함수 이름이 정의된 것을 확인할 수 있다.
- 이 부분은 gcc 컴파일러와 같이 컴파일러가 사용한 mcount 함수의 이름을 확인해야 하며, 아래와 같은 방법으로 확인할 수 있었다.
    
    ### 3-1-1. 크로스 컴파일 환경에서 mcount 함수의 이름 확인하기
    
    - [[Linux] RISC‐V 64bit 개발환경 구축](https://github.com/kosslab-kr/uftrace/wiki/%5BLinux%5D-RISC%E2%80%90V-64bit-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95) 에서 구축한 크로스 컴파일 환경이라면,  `-pg` 옵션으로 컴파일 한 뒤 `objdump` 명령어를 사용하여 확인한다.
        
        ```bash
        $ riscv64-unknown-linux-gnu-gcc -pg -o riscv-test helloworld.c
        $ riscv64-unknown-linux-gnu-objdump -d riscv-test
        ```
        
    
    ### 3-1-2. 네이티브 환경에서 mcount 함수의 이름 확인하기
    
    - RISC-V 64bit 가상 환경 내부에서 확인하고자 한다면, 아래 명령어를 사용하여 `-pg` 옵션으로 컴파일 한 뒤 `objdump` 명령어를 사용하여 확인한다.
        
        ```bash
        $ gcc -pg -o riscv-test helloworld.c
        $ objdump -d riscv-test
        ```
        
    
    ### 3-1-3. objdump 명령으로 확인된 결과 (예시)
    
    - 아래는 크로스 컴파일 환경에서 실행된 `objdump` 실행 결과의 예시로, 네이티브 환경인 RISC-V 64bit 가상 환경이나 보드에서 실행한 결과는 다를 수 있다.
    - 아래에서 확인된 결과로는 **컴파일러에 의해 사용되는 mcount의 함수명은 _mcount 인 것을 확인**할 수 있다.
        
        ```bash
        Disassembly of section .plt:
        
        ......
        
        0000000000010600 <puts@plt>:
           10600:       00002e17                auipc   t3,0x2
           10604:       a28e3e03                ld      t3,-1496(t3) # 12028 <puts@GLIBC_2.27>
           10608:       000e0367                jalr    t1,t3
           1060c:       00000013                nop
        
        0000000000010610 <_mcount@plt>:
           10610:       00002e17                auipc   t3,0x2
           10614:       a20e3e03                ld      t3,-1504(t3) # 12030 <_mcount@GLIBC_2.27>
           10618:       000e0367                jalr    t1,t3
           1061c:       00000013                nop
        
        Disassembly of section .text:
        
        0000000000010620 <_start>:
           10620:       022000ef                jal     10642 <load_gp>
           10624:       87aa                    mv      a5,a0
           10626:       00002517                auipc   a0,0x2
           1062a:       a2253503                ld      a0,-1502(a0) # 12048 <main@@Base+0x1960>
           1062e:       6582                    ld      a1,0(sp)
           10630:       0030                    add     a2,sp,8
           10632:       ff017113                and     sp,sp,-16
           10636:       4681                    li      a3,0
           10638:       4701                    li      a4,0
           1063a:       880a                    mv      a6,sp
           1063c:       f95ff0ef                jal     105d0 <__libc_start_main@plt>
           10640:       9002                    ebreak
        
        ......
        
        00000000000106e8 <main>:
           106e8:       1141                    add     sp,sp,-16
           106ea:       e406                    sd      ra,8(sp)
           106ec:       e022                    sd      s0,0(sp)
           106ee:       0800                    add     s0,sp,16
           106f0:       8786                    mv      a5,ra
           106f2:       853e                    mv      a0,a5
           **106f4:       f1dff0ef                jal     10610 <_mcount@plt>**
           106f8:       67c1                    lui     a5,0x10
           106fa:       72078513                add     a0,a5,1824 # 10720 <_IO_stdin_used+0x8>
           106fe:       f03ff0ef                jal     10600 <puts@plt>
           10702:       4781                    li      a5,0
           10704:       853e                    mv      a0,a5
           10706:       60a2                    ld      ra,8(sp)
           10708:       6402                    ld      s0,0(sp)
           1070a:       0141                    add     sp,sp,16
           1070c:       8082                    ret
        
        000000000001070e <atexit>:
           1070e:       8581b603                ld      a2,-1960(gp) # 12058 <__dso_handle>
           10712:       4581                    li      a1,0
           10714:       b5f1                    j       105e0 <__cxa_atexit@plt>
        ```
        

## 3-2. [RISC-V 64bit 아키텍처] mcount.S에 mcount 함수 구현

### 3-2-1. RISC-V 64bit 아키텍처의 스택 공간 확보 및 Frame Pointer 저장 부분

- RISC-V 64bit 아키텍처의 Frame Pointer와 Stack Pointer 정보는 [4-2-1. RISC-V 아키텍처의 정수 및 부동 소수점 레지스터 목록](https://github.com/kosslab-kr/uftrace/wiki/1.-RISC%E2%80%90V-64bit-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%9D%98-mcount%E2%80%90arch.h-%EA%B5%AC%ED%98%84#4-2-1-risc-v-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%9D%98-%EC%A0%95%EC%88%98-%EB%B0%8F-%EB%B6%80%EB%8F%99-%EC%86%8C%EC%88%98%EC%A0%90-%EB%A0%88%EC%A7%80%EC%8A%A4%ED%84%B0-%EB%AA%A9%EB%A1%9D) 을 참조하면 된다.
    - .cfi 지시문이 포함되어야 하는지는 이슈로 물어보기
    
    ```nasm
    #include "utils/ash.h"
    
    .text
    
    GLOBAL(_mcount)
    	/* setup frame pointer & return address */
    	addi sp, sp, -80             /* stack frame에서 80byte만큼 공간 확보 */
    
    	sd ra, 72(sp)                 // return address 값을 sp + 0x8 위치에 저장
    
      sd s0, 64(sp)                 // s0는 frame pointer register 이므로,
                                    // fp의 값을 sp + 0x8 위치에 저장
      
    	...... (함수 인자 저장 부분)
    
    	addi s0, sp, 80              // frame pointer register(s0)에 이전 스택과 현재 스택의
                                   // 경계가 되는 위치를 넣어주기 위해 확보한 공간만큼
                                   // 더해서 저장
    ```
    

### 3-2-2. RISC-V 64bit 아키텍처의 함수 인자 저장 부분

```nasm
	......

  /* save arguments */
  sd a0, 56(sp)                // a0 인자를 스택에 저장
  sd a1, 48(sp)                // a1 인자를 스택에 저장
  sd a2, 40(sp)                // a2 인자를 스택에 저장
  sd a3, 32(sp)                // a3 인자를 스택에 저장
  sd a4, 24(sp)                // a4 인자를 스택에 저장
  sd a5, 16(sp)                // a5 인자를 스택에 저장
  sd a6, 8(sp)                 // a6 인자를 스택에 저장
  sd a7, 0(sp)                 // a7 인자를 스택에 저장

  ......
```

### 3-2-2. RISC-V 64bit 아키텍처의 mcount_entry 함수 호출 부분

```nasm
  ......

  /* parent location */
  ld t0, 64(sp)
  mv a0, t0

  /* child addr */
  mv a1, ra

  /* mcount_args */
  mv a2, sp

  /* call mcount_entry func */
  call mcount_entry

  ......
```

### 3-2-3. RISC-V 64bit 아키텍처의 함수 인자 복원 부분

```nasm
  ......

  /* restore argunents */
  ld a7, 0(sp)                // 스택에 저장된 여덟 번째 인자를 a7 레지스터에 로드
  ld a6, 8(sp)                // 스택에 저장된 일곱 번째 인자를 a6 레지스터에 로드
  ld a5, 16(sp)               // 스택에 저장된 여섯 번째 인자를 a5 레지스터에 로드
  ld a4, 24(sp)               // 스택에 저장된 다섯 번째 인자를 a4 레지스터에 로드
  ld a3, 32(sp)               // 스택에 저장된 네 번째 인자를 a3 레지스터에 로드
  ld a2, 40(sp)               // 스택에 저장된 세 번째 인자를 a2 레지스터에 로드
  ld a1, 48(sp)               // 스택에 저장된 두 번째 인자를 a1 레지스터에 로드
  ld a0, 56(sp)               // 스택에 저장된 첫 번째 인자를 a0 레지스터에 로드

  /* restore frame pointer */
  ld s0, 64(sp)               // fp 레지스터에 스택에 저장된 frame pointer 값 로드
  ld ra, 72(sp)               // ra 레지스터에 스택에 저장된 return address 값 로드

  addi sp, sp, 80             /* stack frame에서 80byte만큼 공간 해제 */

  ret
END(_mcount)
```

## 3-3. [RISC-V 64bit 아키텍처] 현재까지 구현한 _mcount 함수 검증

- 위에서 만든 _**mcount 어셈블리 코드를 바로 uftrace 프로젝트에 적용하여 테스트가 불가능하기 때문에 다른 방법을 사용**하여 구현된 어셈블리 코드가 맞는지 검증하였다.
- https://github.com/YWHyuk/small_tracer.git 의 코드를 가져와 위에서 작성한 mcount.S로 교체하고, main.c 파일을 일부 수정하였다.
    - 참고 링크 : [[https://www.bhral.com/post/linux-kernel-ftrace-간단한-원리](https://www.bhral.com/post/linux-kernel-ftrace-%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%9B%90%EB%A6%AC)]

- 아래의 명령을 실행하여 git clone 수행
    
    ```bash
    git clone https://github.com/YWHyuk/small_tracer.git
    ```
    

### 3-3-1. small_tracer의 mcount.S 파일 수정

- 기존에 존재하는 mcount.S 파일은 **x86_64 아키텍처를 기준으로 되어있기 때문에, 위에서 만든 RISC-V 아키텍처용으로 변경**해야 한다.
- 대부분의 코드는 동일하지만, 함수를 선언하는 부분과 같이 일부 다른 부분이 있기 때문에 기존 형식을 유지하면서 작성된 RISC-V 아키텍처용 mcount.S는 아래와 같다.

 

```nasm
.text
.global _mcount
_mcount:
    addi sp, sp, -80
    sd ra, 72(sp)
    sd s0, 64(sp)

    # 인자 저장 부분
    sd a0, 56(sp)
    sd a1, 48(sp)
    sd a2, 40(sp)
    sd a3, 32(sp)
    sd a4, 24(sp)
    sd a5, 16(sp)
    sd a6, 8(sp)
    sd a7, 0(sp)
    addi s0, sp, 80
    
    # 함수 호출 부분 (원래는 맞는 값을 설정해서 넘겨야 하지만,
    # 함수의 인자를 임의로 0으로 설정하였음)
    #
    # 또한, dummy_ftrace_func는 나중에 uftrace의 mcount_entry를 호출하는
    # 부분으로 바뀔 예정
    mv a0, zero
    mv a1, zero

    call dummy_ftrace_func

    #인자 복원 부분
    ld a7, 0(sp)
    ld a6, 8(sp)
    ld a5, 16(sp)
    ld a4, 24(sp)
    ld a3, 32(sp)
    ld a2, 40(sp)
    ld a1, 48(sp)
    ld a0, 56(sp)

    ld s0, 64(sp)
    ld ra, 72(sp)

    addi sp, sp, 80
    ret
```

### 3-3-2. small_tracer의 main.c 수정

- 기존의 코드에서 수정해야 할 함수는 dummy_ftrace_func() 함수이며, 이 함수는 python 을 실행하여 화면에 정보를 출력하는 구조로 되어있다.
- 하지만, 우리는 mcount.S가 정상적으로 동작하는지만 검증하기 위한것이기 때문에 아래와 같이 코드를 수정하였다.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

void __attribute__((no_instrument_function)) dummy_ftrace_func(unsigned long ip, unsigned long parent_ip)
{
    printf("dummy_ftrace_func, ip:%ld, parent_ip:%ld\n", ip, parent_ip);
    //char buffer[1024];    
    //sprintf(buffer, "python3 symbol.py --pid %d --addr1 %p --addr2 %p", getpid(), (void*)ip, (void*)parent_ip);
    //system(buffer);
}

int foo()
{
    printf("foo() \n");
    return 1;
}

int bar()
{
    printf("bar() \n");
    return foo();
}

int recursive(int a)
{
    if(!a)
        return 0;
    recursive(a-1);
}

int main()
{
    printf("main() \n");
    bar();
    //recursive(4);
}
```

### 3-3-3. 컴파일 방법

- 아래 명령어를 사용하여 mcount.S 파일과 main.c가 하나의 파일로 컴파일 될 수 있도록 한다.
    - 여기서 uftrace와 차이가 있는게 uftrace는 mcount.s가 타겟 프로그램과 분리되어 있는데 여기서는 타겟 프로그램 내부에 포함하여 빌드함으로써 복잡한 과정 없이 바로 검증이 가능하였다.
        
        ```c
        gcc -pg mcount.S main.c
        ```
        

### 3-3-4. 실행 결과

- 실행 파일을 실행하면 아래와 같이 나와야하며, main(), bar(), foo() 3개의 함수에 각각 _mcount 함수가 적용되었기 때문에 아래와 같이 메시지도 3개가 출력된다.
    - 여기서는 _mcount 어셈블리어 함수만 테스트를 진행하였지만, 동일한 방법으로 mcount_return 어셈블리어 함수도 테스트 할 수 있을 것으로 보인다.