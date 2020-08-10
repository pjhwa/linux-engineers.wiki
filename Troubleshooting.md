### 1. 시스템 Hang을 유발시키는 원인들을 얘기해보고, 그 중 하나에 대해서 설명해보시오.

* 참고 자료
http://morenice.tistory.com/79

### 2. 공유 라이브러리(shared library) 의존성은 어떻게 볼 수 있을까?

* 참고 자료
http://blog.naver.com/PostView.nhn?blogId=hermet&logNo=87860867&parentCategoryNo=9&viewDate=&currentPage=1&listtype=0

### 3. 시스템 콜과 시그널은 어떻게 트레이스할 수 있나?

* 참고 자료
http://www.joinc.co.kr/modules/moniwiki/wiki.php/Site/Development/Env/strace
perf나 dtrace를 씁니다. 위에 글에서, 스트링 사이즈를 256 이상으로 지정하지 않고, 포크 프로세스를 감시하지 않는다면 쓸모 없는 글임을 명백 하에 밝힙니다. 최소 strace -fvs 512 는 줘야 함.

### 4. "filesystem is full" 에러가 발생했다. 그러나 'df' 명령으로는 여전히 여유 공간이 있다고 나온다. 이 상황에 대해서 설명하시오.

* inode 부족일 경우가 있음. df -i 로 inode 상태를 확인
* 파일시스템 full인데도 df 쳐보면 용량이 남아 있다고 나오는건 root가 작업할 수 있는 파일시스템 여유공간을 남겨 놓기 때문임
* 파일시스템은 각각 종류별로 Reservation space를 확보하고 만들어 놓습니다. 명확하게 어떤 상황과 어떤 파일시스템인지 명시할 필요가 있습니다.

### 5. 리눅스 커널이 OOM killer를 동작시켰을 때 어떤 일이 일어나나? 

* OOM Killer가 가장 먼저 죽일 프로세스를 어떻게 선택하나? 
* (상황에 따라 다르지만, 인터뷰이가 어떤 단서들로 답을 찾아가는지와 해당 프로세스를 어떻게 보호할 수 있는 지에 대해서 언급한다면 만족)

* 참고 자료
http://seblog.mirr4u.com/581

### 6. 아파치 웹서버가 사용 중인 로그 파일을 삭제했다. 아직 아파치 웹서버를 재시작하지 않은 상태이다. 어떻게 로그 파일을 복구할 수 있을까?

* 참고 자료
http://rbgeek.wordpre ss.com/2012/08/24/how-to-recover-deleted-apache-log/
http://unix.stackexchange.com/questions/58949/recovering-deleted-file-held-open-by-apache

### 7. 덤프 분석과 관련된 질문은 뭐가 있을까요?
* 커널 panic 이 발생 되었고, 시스템을 재부팅 하여 환경은 복구 했다.
* 이때 본인이 관련 커널 패닉의 발생된 원인이 무엇인지 어떻게 찾아 해결할것인가?
* kdump 프로세서 기동을 통한 core dump 파일이 생성 되도록 하고, 해당 이슈를 분석하는 방향으로….
* kexec 툴을 설치해야 하는 이유는? 원리는? 왜 꼭 리부팅이 필요한지?
* 어떻게 커널은 크래쉬 상태에서 해당 상황에 대한 메모리 덤프를 수행할 수 있는 것인지?
* 그 여력이 있으면 왜 문제를 해결하거나 복구를 시도하지 않고 덤프만 수행하는지?

* 참고 자료
http://fedoraproject.org/wiki/How_to_use_kdump_to_debug_kernel_crashes

### 8. 최대한 실서버와 동일한 환경에서 클라이언트를 테스트해야 한다. 하지만 실서버는 사용할 수 없고 클라이언트 코드도 freeze되어 테스트를 위한 어떤 변경도 할 수 없다. 어떤 전략을 사용하겠는가?

* dns 훼이크
* dtrace 및 ftrace

### 9. HDD가 갑자기 read-only로 바뀌면서 서비스가 중단되었다면 어떻게 정상화시킬 수 있을까 ?
* fsck
* e2fsck 

### 10. load average 가 0.5 ~ 1 사이에서 돌던 널널한 서버가 갑자기 100 이 넘어간다면 어떤 현상이 있으며 어떻게 대처해야 하는지 3가지 경우만 설명해 본다면 ?

* 멀티코어
* Memory starvation, 
* I/O bottleneck 

### 11. Disk 용량이 80%, 90% 차는 것에 대해 어떻게 대응을 할 것인가? (Log, root, Service 등..)
* 만약 알람을 설정을 했다면 왜 했고, 왜 그것에 대한 알람을 받아야 되는가?
