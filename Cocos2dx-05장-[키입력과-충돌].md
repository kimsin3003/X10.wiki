##1. 충돌   
-> 객체들 간의 충돌뿐만 아니라 화면의 특정 영역을 터치하였는지를 확인할 때도 사용된다.    
  
1. containsPoint() 사용: 주체가 되는 객체 -> containsPoint( Point 객체 )  
2. intersectsRect() 사용: 주체가 되는 객체 -> intersectsRect( Rect 객체 )  
  
두 메소드 모두 충돌하면 true를 충돌하지 않으면 false를 반환한다.   

spr->getBoundingBox()로 스프라이트의 영역을 참조한다.  
(사용: Rect rect = spr->getBoundingBox() )   

##2. 키보드 입력 