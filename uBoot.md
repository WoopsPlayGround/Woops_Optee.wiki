# uBoot

## Environment 

Base Fork : https://github.com:linaro-swg/u-boot.git

This is just a mirror of the official U-boot git. The patches should be upstreamed.

## WorkFlow

![uBoot Sequence Diagram](images/uboot/uBoot_seqDiagram.png
"uBoot Sequence Diagram")

1 : startup code 
-	_start에서 시작
-	Reset으로 jump

2 : reset 에서 초기화 수행
-	Vector 설정
-	EL 1, EL2, EL3 초기화 수행
-	Little endian, MMU disable, I/D cache Disable

3 : lowlevel_init 
-	별 거 하는게 없음

4 : _main
-	UBoot Startup Code 에서 Target independent 한 단계로서, C코드가 돌 수 있도록 환경 설정 완료 후 board_init_f 함수 호출
-	5~6 : Board_init_f를 호출하기 위해 stack 초기화 수행(GD, Global data Structure는 수행하지 않는 듯함)
-	7 : board_init_f 호출
(아직 하드웨어 설정이 덜 된 상태이기 때문에) DRAM 상에서 실행하기 위해 하드웨어 설정을 한다. 
board_init_f에서 계산 된 목적지 주소에 relocate_code()를 호출하여 Uboot를 재배치한다.
SPL일 경우 코드 재배치는 수행하지 않는다.
-	Board_init_r 호출을 위한 환경을 설정, BSS, (초기화 된)non-const Data 데이터 등이 System RAM으로 설정된다.
일부 CPU는 메모리 관련한 추가작업이 존재할 시, c_runtime_cpu_setup을 호출.
-	Board_init_r로 점프
init_sequence_r 내의 내용들 수행, 마지막엔 main_loop 수행.

![uBoot Sequence Diagram2](images/uboot/uBoot_seqDiagram2.png
"uBoot Sequence Diagram2")



![uBoot Sequence Diagram3](images/uboot/uBoot_seqDiagram3.png
"uBoot Sequence Diagram3")

결론은 ATF로 점프함.
자세하게 적자니 시간이 너무 걸림...

StarUML로 그린 원본파일도 같이 올려둠. Git 내려받으면 Images 폴더에 넣어둠.
