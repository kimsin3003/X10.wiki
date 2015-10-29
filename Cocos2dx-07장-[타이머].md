타이머: 코코스에서는 타이머를 스케쥴(schedule)이라고 한다. 매개변수 어떻게 주느냐에 따라 구현 방법이 달라진다.   
  
## schedule  
사용: init에서 this->schedule( (schedule_selector (NAME_SPACE::METHOD_NAME), DELTA_TIME )  
의미: 일정한 시간 간격으로 전달 받은 메서드를 실행한다.  
<주의>   
1.schedule에 전달하는 메서드는 float delta 라는 매개변수에는 직전에 호출된 시간과 현재 호출된 시간의 차이 값이 대입된다.    
2. 스케쥴의 시간은 AppDelegate에서 설정한 setAnimationInterval 메소드의 시간에 종속된다. 즉 메인 애니메이션의 시간 간격이 0.1초인 경우 스케줄 시간 간격(delta)를 0.05초로 설정해도 0.1초마다 호출된다.
 
ex) void func(float delta)   
  
응용사용: 세번째 매개변수 - 반복 횟수 네번째 매개변수 - 처음 대기 시간    
  
## schedule update  
사용: init에 this->scheduleUpdate(); & update() 함수 구현  
의미: 등록하면 update() 메서드를 호출한다. 그래서 scheduleUpdate()를 사용하면 꼭 update()를 구현해야 한다. 시간 간격을 따로 지정하지 않기 때문에 메인 애니메이션 시간 간격으로 호출한다. 
  
## schedule once  
사용: this->scheduleOnce( schedule_selector(NAME_SPACE::METHOD_NAME), DELTA_TIME );    
의미: 전달한 시간만큼 대기한 후에 전달한 메서드를 한번만 호출한다.  
  
## uncschedule  
사용: schedule(schedule_seletor(NAME_SPACE::METHOD_NAME))  
의미: 한 개의 스케줄을 정지한다.  
  
사용: unscheduleAllSelectors()  
의미: 모든 스케쥴을 중지한다.  
  
사용: unscheduleUpdate()  
의미: update()만 중지한다.  
