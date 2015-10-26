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
(Paul : 요 부분이 이해가 안갑니다... 현재 크기에 상관없다는게???)  
   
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
 
##3. 응용 액션  
  
시퀀스 액션(Sequence Action) : 2개 이상의 액션을 순차적으로 실행한다.   
auto sequence_action = Sequence::create(act0, act1, act2, NULL);  
\* 마지막에는 액션의 끝을 알리기 위해 NULL을 전달해야 한다.
  
스폰 액션(Spawn Action) : 동시에 2개 이상의 액션을 실행한다.  
auto spawn_action = Spawn::create(act0, act1, NULL);  
\* 마찬가지로 NULL을 전달해야 한다.
   
리버스 액션(Reverse Action) : 실행했던 액션을 반대로 실행시킨다.  
auto action = MoveBy::create(3.0, Point(100, 100));  
auto reverse_action = action->reverse();  
\* By 액션에 적용해야 제대로 된 액션을 얻을 수 있다.  
  
딜레이타임 액션(Delay Time Action) : 지정된 시간만큼 기다린다.  
auto delay_action = DelayTime::create(3.0);  
  
유한반복(Repeat)액션/무한반복(RepeatForever)액션 : 지정된 액션을 지정된 횟수만큼 반복한다.   
auto action = MoveBy(3.0, Point(300, 300));  
auto finite_repeat_action = Repeat::create(action, 3);  
auto forever_repeat_action = ForeverRepeat::create(action);  
   
이즈 액션(Ease Action) : 특정한 가속도를 주어서 실행한다.    

In, Out, InOut 액션 : 속도를 빠르게 해준다.
In: 앞부분에 가속도가 적용된다.  
Out: 뒷부분에 가속도가 적용된다.  
InOut: 앞부분과 뒷부분에 가속도가 적용된다.  
  
EaseIn, EaeOut, EaseInOut 액션 : 속도를 느리게 해준다.   
EaseIn : 앞부분에서 느리고 뒷부분으로 갈수록 빠르게 변화한다.  
EaseOut : 앞부분에서 빠르고 뒷부분으로 갈수록 느리게 변화한다.  
EaseInOut : 앞부분에서는 느리게 했다가 중간 부분에서 가장 빠르고 다시 뒷부분에 갈수록 느리게 변화한다.  
    
매개변수: 실행할 액션, 가속도  
사용: auto EaseIn::create(action, 3.0);  
 
EaseSineIn EaseSineOut EaseSineInOut : 천천히 느려지는 부분과 빠르게 변화하는 부분의 차이가 적다.  
  
EaseExponentialIn, EaseExponentialOut, EaseExponentialInOut : 천천히 느려지는 부분과 빠르게 변화하는 부분의 차이가 크다.  
  
EaseElasticIn, EaseElasticOut, EaseElasticInOut : 고무줄처럼 튕기는 효과를 준다.  
  
EaseBounceIn, EaseBounceOut, EaseBounceInOut : 공이 튕기는 듯한 효과를 준다.  
  
EaseBackIn, EaseBackOut, EaseBackInOut : 뒤로 이동했다가 도착지점으로 이동한다.  

매개변수: 실행할 액션  
사용: auto EaseElasticIn::create(action);  
     
콜 펑션 액션(Call Function Action)     
CallFunc: CC_CALLBACK_0()에 호출할 메소드와 타깃을 지정한다.    
auto action = CallFunc::create(CC_CALLBACK_0(HelloWorld::setCallFunc, this));  
  
CallFuncN : CC_CALLBACK_1()에 호출할 메소드, 타깃, 메소드의 매개변수를 받는다.  
auto action = CAllFuncN::create(CC_CALLBACK_1(HelloWorld::setCallFunc, this, (void*)"Hello World!"));    
  
## CALL_BACK_X 는 매개변수로 Ref형 자료만 받을 수 있다. 
  