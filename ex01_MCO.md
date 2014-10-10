# 개요
MCO 예제는 STM32 MCU의 MCO 핀을 이용해 클럭 동작 여부를 확인할 수 있는 예제입니다. STM32 MCU에서는 내장 RC 오실레이터, 외장 크리스털, 외장 오실레이터 등 여러가지 클럭 옵션을 사용할 수 있습니다. MCO는 자신이 원하는 클럭 옵션이 제대로 설정되어 정상적으로 동작하는지 확인하는 가장 정화한 방법입니다. MCO 기능은 지정한 클럭 파형을 그대로 MCO1(PA8) 핀으로 출력하는 기능입니다. 이 예제에서는 PLL 출력을 2분주 해서 MCO1 핀으로 출력합니다. [System Clock](systemclock) 페이지의 그림을 자세히 들여다 보면 MCO1과 PLL output이 연결되어 있는 것을 확인할 수 있습니다.

# 관련 Peripheral
* [GPIO](peripheral_gpio)
* [System Clock](systemclock)

# 소스 살펴보기
main.c 파일 하나로 구성되어 있습니다.

**32 line:**

    #include "stm32f4xx.h"
기본적인 헤더 파일을 include하고 있습니다. StdPeriph library를 사용하는 경우에는 필수적으로 include해야 하는 헤더 파일입니다.

**11 line:**

    GPIO_InitTypeDef GPIO_InitStructure;
main()에서 필요한 변수를 선언했습니다. 이 예제에서는 PA8 핀과 MCO 기능을 설정하기 위해 GPIO_InitStructure 구조체 변수가 필요합니다.

**13 line:**
    RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_GPIOA, ENABLE);

    // Configure MCO1 (PA8) as alternate function, push-pull
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_8;
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF;
    GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_100MHz;
    GPIO_InitStructure.GPIO_PuPd  = GPIO_PuPd_NOPULL;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    // Configure MCO1 output to System Clock output / 2
    RCC_MCO1Config(RCC_MCO1Source_PLLCLK, RCC_MCO1Div_2);
PA8이 속한 GPIOA를 enable 하고, PA8을 MCO 출력으로 설정합니다. MCO 출력을 위해서 GPIOA의 GPIO_Pin_8을 AF 모드에 push-pull 출력, 속도 100MHz, pull-up/pull-down 저항 사용안함으로 설정했습니다.

마지막으로 RCC_MCO1Config()를 사용해 MCO1 핀에 PLL 클럭을 2분주한 파형을 출력하도록 설정합니다. myCortex-STM32F4 보드에서는 PLL을 사용해 메인 클럭으로 168MHz를 사용합니다. 반면 GPIO에서 출력할 수 있는 최대 속도의 클럭은 100MHz 입니다. 따라서 168MHz를 2분주 한 84MHz를 출력하도록 설정한 것입니다.

# 실행 방법
프로젝트를 빌드해서 다운로드 한 다음 오실리코스코프를 이용해 PA8 핀을 관찰합니다. 84MHz 파형이 보인다면 정상입니다.

![MCO 84MHz 출력](img/ex01_MCO/MCO_84MHZ_waveform.png)
