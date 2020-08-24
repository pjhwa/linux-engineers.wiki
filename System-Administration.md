### 1. SAN, NAS, DAS의 차이점은 무엇인지 설명하시오.

* DAS(Direct Attached Storage): 호스트에서 스토리지 또는 디스크로 1:1 직접 연결
* NAS(Network Attached Storage): 네트워크에 연결된 스토리지 (여러 대의 호스트가 network interface를 통해 NAS 스토리지로 N:1 연결 가능)
* SAN(Storage Area Network) : 스토리지를 위한 네트워크 (여러 대의 호스트가 host bus adapter를 통해 스토리지로 N:1 연결 가능)

> 참고 자료:
<br> http://daddycat.blogspot.kr/2011/05/das-nas-san.html

### 2. chroot에 대해서 설명하시오.

어떤 디렉터리에서든 해당 명령이 실행된 위치를 가장 최상위 /(root) 디렉터리로 인식하게 해주는 커맨드.

### 3. 2자로 된 유닉스 명령어를 모두 말해보시오. 그것의 용도는 무엇인지 말해보시오. 2자로 된 명령어를 모두 찾을 수 있는 방법은 무엇인가?

* `find / -name '[a-z][a-z0-9]' -type f `
* `find /usr/{bin,sbin} -name '??' -ls `

### 4. 각 파일시스템의 최대 허용 파티션 크기와 파일 크기에 대해서 설명해보시오.

* 파일시스템의 종류(ext, XFS, GFS, FAT16/32, NTFS, UFS, tmpFS…)

![](https://user-images.githubusercontent.com/2810001/89788092-8f3e0480-db59-11ea-8342-8e590bd3f0b0.png)
> 참고 자료:
<br> https://access.redhat.com/solutions/1532

### 5. FUSE와 파일시스템의 차이는? 성능 차이를 무시하고라도 FUSE는 쓸만한가?

FUSE는 Filesystem in Userspace이며, 파일시스템 위에 가상의 사용자 파일시스템을 말한다.

### 6. Device Tree에 대해서 아는 대로 얘기해보라.

하드웨어를 서술하는 하나의 데이터 구조

> 참고 자료:
<br>https://www.kernel.bz/boardPost/118684/3

### 7. 좀비(zombie) 프로세스에 대해서 설명하시오.

부모 프로세스보다 먼저 자식 프로세스가 비정상적으로 종료되면서 메모리에 남아 있는 자식 프로세스

### 8. Shell이란 무엇인가?

인터렉티브 응용프로그램 로더

> 참고 자료:
<br> https://ko.wikipedia.org/wiki/셸

### 9. 리눅스 서버에 원격으로 접근할 수 있는 방법과 장단점을 나열하시오.

telnet, ssh, rsh, scp …

> 참고 자료:
<br>https://ko.wikipedia.org/wiki/텔넷
<br>https://ko.wikipedia.org/wiki/시큐어_셸
<br>https://ko.wikipedia.org/wiki/리모트_셸

### 10. load average (/proc/loadavg) 값은 각각 어떤 의미고 어떻게 해석해야 하는가?

* Load Average는 실행 중인 프로세스의 I/O(b) 작업때문에 대기 중인 프로세스(r)의 개수를 더한 값이다.
* uptime으로 현재 Load Average 수치(1분, 5분, 15분)를 확인하고, vmstat으로 프로세스의 종류(r열, b열)와 개수를 확인한다.
* `cat /proc/sched_debug`를 통해 더 자세한 정보를 확인할 수 있다.(특히, nr_running, runnable tasks 항목이 중요하다.)

### 11. LVM structure에 대해서 설명해보시오.

로지컬 볼륨 관리자

* PV(Physical Volume): 물리적인 디바이스 블록
* VG(Volume Group):  물리적인 디바이스를 하나의 가상 디바이스 블록으로 그룹핑한 것
* LV(Logical Volume): VG로 그룹핑된 볼륨을 논리적인 블록디바이스(파티션)으로 만드는 것

### 12. 리눅스 배포본을 비교해보시오. (Red Hat, CentOS, Oracle Linux, SUSE, Ubuntu)

> 참고 자료:
<br> https://post.naver.com/viewer/postView.nhn?volumeNo=28035064&memberNo=36733075