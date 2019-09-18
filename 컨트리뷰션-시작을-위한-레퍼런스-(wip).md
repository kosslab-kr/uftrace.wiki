- A팀: 개발자팀 (내부 개선 작업)
- B팀: 사용자팀 (사용 사례 발굴 및 적용)
- C팀: 문서화팀 (man 페이지 한글화 및 wiki 개선)

B팀
- MySQL/InnoDB (관련 #830)
- STL 자료구조 비교 (관련 #877)
- C++ Boost/Poco 라이브러리 (관련 #802)
- Libreoffice (#756)
- Firefox (#750)
- Chrome (#642, #721)
- V8 (#617)
- AOSP (#433)
- QT program (#269)
- DPDK (#878)
- etc.. (spidermonkey??)

uftrace for tracking MySQL/InnoDB function calling #830
Analysis reports for STL implementation comparison (libstdc++, libc++, MS STL) #877
exception handling problem on Poco App #802
LibreOffice cannot be traced with -la option #756
uftrace for chrome #642
Another problem on tracing (ARM) chrome #721
tricky way to trace the javascript running with v8. #617
Support build on Android (AOSP) #433
A problem shown in --nest-libcall while running a Qt program. #269
segfault on DPDK #878


C팀 
- man 페이지 한글화 번역 (#880)
- man 페이지 누락된 기능 추가 (#631)
  (ex, @kernel -> @k 로 가능하지만 문서화 안되어있음)
- 코드 가독성 개선 (주석) (#881)
- 튜토리얼 페이지 개선 (#768)
- uftrace Internal 문서 개선 (v0.7 -> v0.93)
- Bash-completion 개선 (#873)

Support man pages written in Korean #880
Improve the code readability with more comments #881
Please help us for Tutorial wiki page update #768
Enhance bash-completion? #873
uftrace internal 문서 - https://www.dropbox.com/s/fyz7q2onl7ea422/uftrace_internals.pdf?dl=0
utils: enable @k as an abbreviated form of @kernel #631