# 0) 예상되는 RISC‐V 아키텍처 포팅 작업 순서
[0. 포팅 작업 순서](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-0.-%ED%8F%AC%ED%8C%85-%EC%9E%91%EC%97%85-%EC%88%9C%EC%84%9C)

# 1) RISC-V 개발환경 구축
## [1. Linux 개발환경 구축](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-1.-Linux-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95)
## [2. Windows 개발환경 구축](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-1.-Windows-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95)
## [3. macOS 개발 환경 구축 (진행중))](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-1.-macOS-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95-(%EC%A7%84%ED%96%89%EC%A4%91))

# 2) RISC-V 포팅 진행
## [1. mcount‐arch.h 구현 과정](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-2.-mcount%E2%80%90arch.h-%EA%B5%AC%ED%98%84-%EA%B3%BC%EC%A0%95)
## [2. cpuinfo.c 구현 과정](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-2.-cpuinfo.c-%EA%B5%AC%ED%98%84-%EA%B3%BC%EC%A0%95)
## [3. mcount.S 구현 과정](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-2.-mcount.S-%EA%B5%AC%ED%98%84-%EA%B3%BC%EC%A0%95)
## [4. plthook.S 구현 (진행 예정)](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-2.-plthook.S-%EA%B5%AC%ED%98%84-(%EC%A7%84%ED%96%89-%EC%98%88%EC%A0%95))
## [5. mcount‐support.c 구현 과정 (진행 예정)](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-2.-mcount%E2%80%90support.c-%EA%B5%AC%ED%98%84-%EA%B3%BC%EC%A0%95-(%EC%A7%84%ED%96%89-%EC%98%88%EC%A0%95))

# 3) 부록
## [mcount.S 관련 사전 지식](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-mcount.S-%EA%B4%80%EB%A0%A8-%EC%82%AC%EC%A0%84-%EC%A7%80%EC%8B%9D)
## [VS Code로 QEMU 내부 접근](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-VS-Code%EB%A1%9C-QEMU-%EB%82%B4%EB%B6%80-%EC%A0%91%EA%B7%BC)
## [PLT와 GOT는 무엇인가? (진행 예정)](https://github.com/kosslab-kr/uftrace/wiki/%5BRISC%E2%80%90V-64%5D-PLT%EC%99%80-GOT%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%3F-(%EC%A7%84%ED%96%89-%EC%98%88%EC%A0%95))


Copyright by **[gichoel](https://github.com/gichoel)**