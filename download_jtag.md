JTAG 장치를 사용해서 펌웨어를 다운로드 하는 경우에는 EWARM에서 바로 다운로드 할 수 있습니다. EWARM에서는 프로젝트 설정에서 사용하는 JTAG 장치에 맞는 설정을 해야 합니다. myCortex-STM32F4 예제는 ST-Link/V2 장치에 맞춰 설정이 되어 있습니다. ST-Link/V2가 아닌 다른 JTAG 장치를 사용하시는 경우 프로젝트 설정에서 사용하는 JTAG 장치를 선택하고 SWD 혹은 JTAG 관련 인터페이스를 설정해야 합니다. 또한 별도의 flash programming 방법이 있는 경우에는 관련 설정도 해야 합니다. 자세한 내용은 JTAG 장치 제조사의 자료를 참고하시기 바랍니다.

JTAG 장치와 myCortex-STM32F4 보드를 20핀 케이블로 서로 연결합니다. 그리고 myCortex-STM32F4에 적절한 전원을 공급해 줘야 합니다.

EWARM에서 JTAG으로 다운로딩 하기 위해서는 작업할 프로젝트를 open 해 놓은 상태에서 Project->Download->Download active application 메뉴를 선택하거나 툴바에서 "Download without debug" 버튼을 클릭하면 됩니다.

![menu](img/download_jtag/menu.png)

![progress](img/download_jtag/downloading.png)

# 관련 페이지

- [JTAG 장치](개발 환경/#jtagswd)

