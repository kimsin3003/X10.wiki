##1. 충돌   
-> 객체들 간의 충돌뿐만 아니라 화면의 특정 영역을 터치하였는지를 확인할 때도 사용된다.    
  
1. containsPoint() 사용: 주체가 되는 객체 -> containsPoint( Point 객체 )  
2. intersectsRect() 사용: 주체가 되는 객체 -> intersectsRect( Rect 객체 )  
  
두 메소드 모두 충돌하면 true를 충돌하지 않으면 false를 반환한다.   

spr->getBoundingBox()로 스프라이트의 영역을 참조한다.  
(사용: Rect rect = spr->getBoundingBox() )   
  
안드로이드에서는 intersetsRect가 안된다. 직접 만들어써야함.


##2. 키보드 입력 & 마우스 입력
[링크참고](http://jwvg0425.tistory.com/7)  
개요: init 함수에 이벤트 리스너를 선언하고 해당 이벤트가 발생하면 수행할 함수를 정의한다.  
Tip: CC_CALL_BACK 메크로 기능을 먼저 공부한다.  

###키보드 입력
헤더:  
```c++
virtual void onKeyPressed(cocos2d::EventKeyboard::KeyCode keyCode, cocos2d::Event* event);
virtual void onKeyReleased(cocos2d::EventKeyboard::KeyCode keyCode, cocos2d::Event* event);
```
   
본문에는 :
  
```c++
// creating a keyboard event listener
auto listener = EventListenerKeyboard::create();
listener->onKeyPressed = CC_CALLBACK_2(KeyboardTest::onKeyPressed, this);
listener->onKeyReleased = CC_CALLBACK_2(KeyboardTest::onKeyReleased, this);
_eventDispatcher->addEventListenerWithSceneGraphPriority(listener, this);
```
    
이렇게 해놓고 각각의 콜백 함수를 구현하면 됩니다.   
cocos2d::EventKeyboard::KeyCode 이 값으로 어떤 키가 눌렸는지 정보를 전달받게 됩니다.  
  
```c++
// Implementation of the keyboard event callback function prototype
void KeyboardTest::onKeyPressed(EventKeyboard::KeyCode keyCode, Event* event)
{
	log("Key with keycode %d pressed", keyCode);
}
void KeyboardTest::onKeyReleased(EventKeyboard::KeyCode keyCode, Event* event)
{
	log("Key with keycode %d released", keyCode);
}
```
  
따로 키를 길게 누르는 것을 감지하는 명령어는 없기 때문에,  
onKeyPressed 와 onKeyReleased 를 적절히 활용해서 구현해야 합니다.   

  
###마우스 입력

마우스 이벤트도 EventListenerMouse 클래스를 이용해 만들어 주시면 됩니다.  
콜백으로 해당 함수 불러오시면 됩니다.   

```C++
_mouseListener = EventListenerMouse::create();
_mouseListener->onMouseMove = CC_CALLBACK_1(MouseTest::onMouseMove, this);
_mouseListener->onMouseUp = CC_CALLBACK_1(MouseTest::onMouseUp, this);
_mouseListener->onMouseDown = CC_CALLBACK_1(MouseTest::onMouseDown, this);
_mouseListener->onMouseScroll = CC_CALLBACK_1(MouseTest::onMouseScroll, this);
_eventDispatcher->addEventListenerWithSceneGraphPriority(_mouseListener, this);
```
해당 함수에서는 이벤트를 마우스이벤트로 형변환 해서 사용하면 됩니다. 

```c++
void MouseTest::onMouseDown(Event *event)
{
	EventMouse* e = (EventMouse*)event;
	string str = "Mouse Down detected, Key: ";
	str += tostr(e->getMouseButton());
	log(str);
}
```
  

###터치 입력
```c++
void HelloWorld::onEnter(){
    //...
     
    auto listener = EventListenerTouchOneByOne::create();
 
    // 핸들링된 터치 이벤트를 터치 이벤트 array에서 지우겠다는 의미이다.
     listener->setSwallowTouches(true);
 
     listener->onTouchBegan = CC_CALLBACK_2(HelloWorld::onTouchBegan, this);
     listener->onTouchMoved = CC_CALLBACK_2(HelloWorld::onTouchMoved, this);
     listener->onTouchCancelled = CC_CALLBACK_2(HelloWorld::onTouchCancelled, this);
     listener->onTouchEnded = CC_CALLBACK_2(HelloWorld::onTouchEnded, this);
 
    // 터치리스너의 우선순위를 (노드가) 화면에 그려진 순서대로 한다.
     _eventDispatcher->addEventListenerWithSceneGraphPriority(listener, this);
 
    //...
 
}  

//콜백함수들은 마우스 이벤트와 달리 Touch매개변수도 가져야한다.
//마우스 이벤트와 달리 onTouchBegan함수만 반드시 bool을 반환해야한다.
bool HelloWorld::onTouchBegan(Touch* touch, Event* unused_event){
 
    Point location = touch->getLocation(); // getLocationInView는 터치모드에서 기준좌표가 바뀌므로 쓰지않는다.
    //.....
    return true;
 
}
 
void HelloWorld::onTouchMoved(Touch* touch, Event* unused_event){}
 
void HelloWorld::onTouchCancelled(Touch* touch, Event* unused_event){}
 
void HelloWorld::onTouchEnded(Touch* touch, Event* unused_event){}
```
    
