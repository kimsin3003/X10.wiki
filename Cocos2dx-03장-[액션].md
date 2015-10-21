##1. 액션 기능 <br>  
spr->runAction(action)  

##2. 기본 액션 <br>  
##-위치  
MoveBy MoveTo    
매개변수: 시간, 위치  
사용: auto action = MoveTo(By)::create(3.0, Point(100,100));  
By: **현재 위치를 기준으로** 3초 동안 (100,100)만큼 이동한다.  
To: **현재 위치에서** 3초 동안 (100,100)으로 이동한다.  

JumpBy JumpTo    
매개변수: 시간, 위치, 높이, 횟수   
사용: auto action = JumpBy(To)::create(3, Point(100,100), 150, 10);  
By: **현재 위치를 기준으로** 3초 동안 (100,100)만큼 '150 높이로' '10번' 점프하며 이동한다.
To: **현재 위치에서** 3초 동안 (100,100)만큼 '150'높이로 '10번' 점프하며 이동한다.
  
BezierBy BezierTo    
매개변수: 시간, 베지어 인스턴스  
사용:  

1. 베지어 인스턴스 생성 및 멤버 설정  
ccBezierConfig bezierConfig;  
bezierConfig.controlPoint_1 = Point(200, 250);  
bezierConfig.controlPoint_2 = Point(400, 150);  
bezierConfig.endPosition = Point(450, 50);    

2. BezierBy(To) 액션에 매개변수 전달  
auto action = BezierBy(To)::create(3.0, bezierConfig);  

기능: 3초 동안 베지어 곡선을 그리며 베지어 인스턴스의 endPosition으로 이동한다.  

Place: 지정한 위치로 옮긴다. (setPosition()과 기능은 동일하지만 sequence action과 연계 가능하다.
사용: auto action = Place::create(Point(200,200));    

##-크기  
ScaleBy ScaleTo    
매개변수: 시간, 배수
사용: auto action = ScaleBy(To)::create(3.0, 2.0);  
By: **현재 크기에서** 3초 동안 크기가 2배로 된다.  
To: **현재 크기에 상관없이** 3초 동안 크기가 2배로 된다.  
   
##-회전  
rotateBy rotateTo  
매개변수: 시간, 각도    
사용: auto action = RotateBy(To)::create(3.0, 700);  
By: ""현재 각도에서"" 3초 동안 시계방향으로 700도 회전한다.  
To: ""현재 각도와 상관없이"" 3초 동안 반시계방향으로 20도 회전한다.    
RotateTo는 입력한 각도로 가장 빠르게 이동할 수 있는 방향으로 이동한다.  
(1. 700 - 360 = 340 2. 340 > 20 3. -20)  

##-출력  
Show : setVisible() 값을 true 로 변경한다.   
  
Hide : setVisible() 값을 false 로 변경한다.
ToggleVisibility : setVisible() 값을 true이면 false로, false이면 true로 변경한다.  
     
Blink  
매개변수: 시간, 횟수  
사용: auto action = Blink::create(3.0, 10);    
기능: 3초 동안 10회 깜박거린다.
 
##-투명도  
FadeIn : 지정된 시간 동안 객체의 투명도를 0에서 255로 변하게 한다.  
FadeOut : 지정된 시간 동안 객체의 투명도를 255에서 0으로 변하게 한다.  
FadeTo : 지정된 시간 동안 지정한 투명도로 변경해준다. (ex auto action = FadeTo::create(3.0, 127);  
   
##-색상  
TintBy/TintTo : 지정된 시간 동안 지정한 RGB 값으로 색상을 변경한다.  
사용: auto action = TintBy(To)::create(3.0, 255, 0, 0);  
 
##3. 응용 액션 <br>  
1.시퀀스 액션(Sequence Action)  
2. 스폰 액션(Spawn Action)
