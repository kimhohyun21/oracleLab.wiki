아래의 방법은 고정IP를 가졌을 때, 유용함.

### 1. oracle File 수정
  * 명령어프롬프트에서 ipconfig로 자신 컴퓨터의 ip확인  
  * "C:\app\sist\product\11.2.0\dbhome_1\NETWORK\ADMIN" 에 접속
  * listener.ora와 tnsnames.ora 파일의 localhost를 본인 컴퓨터의 IP로 수정

### 2. 방화벽 설정 변경
  * "제어판\시스템 및 보안\Windows 방화벽"에 접속
  * 고급설정에서 인바운드 규칙 > 새규칙을 선택
  * 규칙 종류를 "포트"로 선택하여 진행
  * 포트 번호는 oracle 포트 "1521"로 입력, 규칙 이름은 적당히 지정하여 저장
  * 저장 후 규칙 속성에서, 에지 통과 허용 설정
