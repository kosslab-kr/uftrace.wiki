- 해당 페이지는 RISC-V 아키텍처 환경으로 포팅하며 식별된 이슈들을 정리하는 페이지
- RISC-V 아키텍처로 포팅하는 과정에서 식별된 이슈는 대부분 작업 진행 내역에서 해결되겠지만, 일단 무시하고 넘어가도 되는 이슈들도 존재할 것이라고 생각됨
- 따라서, 별도의 페이지를 만들어 이력을 관리하고자 함

## 1. uftrace 개발을 위한 의존성 관련 패키지 설치 시 식별된 문제

### 1-1. **/misc/install-deps.sh 를 실행 후 ./configure 명령을 실행한 결과**

- 아래 그림과 같이 libluajit 패키지가 OFF 된 것을 확인할 수 있는데, Ubuntu 23.04 RISC-V 64bit 환경에서는 libluajit-5.1-dev 패키지가 존재하지 않음
    
    ![image](https://github.com/kosslab-kr/uftrace/assets/2568757/3c0ad28e-7ab9-45ac-bc4f-3b68406df592)
    

- 다만, libluajit-5.1-common 패키지는 존재하기 때문에 추후 대체 가능한지 테스트가 필요하며 현 상황에서는 lua 스크립팅 언어를 사용하지 않으면 설치하지 않아도 된다고 판단하였기 때문에 무시하고 다음 단계 진행 **(추후 해당 패키지 필요 시 설치 방법을 찾아야 함)**

## 2. RISC-V 64bit 환경에서 uftrace 빌드 실행 시 식별된 문제

### 2-1. **mcount-arch.h 를 찾을 수 없는 문제**

- 아래 그림과 같이 빌드가 되는듯 하다가 mcount-arch.h 파일이 없다는 오류가 뜨며 빌드가 실패하는 것을 확인할 수 있음
    
    ![image](https://github.com/kosslab-kr/uftrace/assets/2568757/40ced158-740a-41f4-b0d6-9c8a4910b563)
    

- 빌드는 실패하였지만 이는 정상적인 상황으로, Makefile의 60번 째 줄인 `COMMON_CFLAGS += -iquote $(srcdir) -iquote $(objdir) -iquote $(srcdir)/arch/$(ARCH)`에서 3번째 -iquote에 의해 `uname -m` 명령어 실행시 나온 아키텍처 명과 일치하는 폴더를 불러오는데현재 arch 폴더 아래에는 riscv와 관련된 폴더와 하위 파일들이 없기 때문
- 해당 문제는 [[1. RISC-V 64bit 아키텍처의 mcount-arch.h 구현](https://www.notion.so/1-RISC-V-64bit-mcount-arch-h-9ae04ced8c2a4ff1bb5eca5b86bdaff2?pvs=21)](https://www.notion.so/1-RISC-V-64bit-mcount-arch-h-9ae04ced8c2a4ff1bb5eca5b86bdaff2?pvs=21) 문서에서 해결할 예정