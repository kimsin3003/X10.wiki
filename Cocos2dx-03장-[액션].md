##1. 액션 기능 <br>  
spr->runAction(act)
##2. 기본 액션 <br>  
-위치  
MoveBy MoveTo    
매개변수: 시간, 위치  
사용: auto action = MoveTo(By)::create(3.0, Point(100,100));  
By: *현재 위치를 기준으로* 3초 동안 (100,100)만큼 이동한다.  
To: *현재 위치에서* 3초 동안 (100,100)으로 이동한다.  

JumpBy JumpTo    
매개변수: 시간, 위치, 높이, 횟수   
사용: auto action = JumpBy(To)::create(3, Point(100,100), 150, 10);  
By: *현재 위치를 기준으로* 3초 동안 (100,100)만큼 '150 높이로' '10번' 점프하며 이동한다.
To: *현재 위치에서* 3초 동안 (100,100)만큼 '150'높이로 '10번' 점프하며 이동한다.
  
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

-크기  
ScaleBy ScaleTo  
매개변수:  
사용법: Scal  
-회전  
rotateBy rotateTo  

-출력  
Show Hide Blink ToggleVisibility  
  
-투명도  
FadeIn FadeOut FadeTo  
  
-색상  
TintBy TintTo
##3. 응용 액션 <br>
