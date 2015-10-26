##1. 충돌   
-> 객체들 간의 충돌뿐만 아니라 화면의 특정 영역을 터치하였는지를 확인할 때도 사용된다.    
  
1. containsPoint() 사용: 주체가 되는 객체 -> containsPoint( Point 객체 )  
2. intersectsRect() 사용: 주체가 되는 객체 -> intersectsRect( Rect 객체 )  
  
두 메소드 모두 충돌하면 true를 충돌하지 않으면 false를 반환한다.   

spr->getBoundingBox()로 스프라이트의 영역을 참조한다.  
(사용: Rect rect = spr->getBoundingBox() )   

##2. 키보드 입력 & 마우스 입력
[링크참고](http://jwvg0425.tistory.com/7)  
개요: init 함수에 이벤트 리스너를 선언하고 해당 이벤트가 발생하면 수행할 함수를 정의한다.  
Tip: CC_CALL_BACK 메크로 기능을 먼저 공부한다.  

###키보드 입력
헤더:  

	virtual void onKeyPressed(cocos2d::EventKeyboard::KeyCode keyCode, cocos2d::Event* event);
	virtual void onKeyReleased(cocos2d::EventKeyboard::KeyCode keyCode, cocos2d::Event* event);
  
본문에는 :

 
 	auto keylistener = EventListenerKeyboard::create();
	keylistener->onKeyPressed = CC_CALLBACK_2(CKeypadLayer::onKeyPressed, this);
	keylistener->onKeyReleased = CC_CALLBACK_2(CKeypadLayer::onKeyReleased, this);
	_eventDispatcher->addEventListenerWithSceneGraphPriority(keylistener, this);

이렇게 해놓고 각각의 콜백 함수를 구현하면 됩니다.  
cocos2d::EventKeyboard::KeyCode 이 값으로 어떤 키가 눌렸는지 정보를 전달받게 됩니다. 

	void CKeypadLayer::onKeyPressed(EventKeyboard::KeyCode keyCode, Event* event)
	{
		//이런 식으로 키 값에 따라 처리를 하면 된다
		int nIndex = 0;
		switch (keyCode)
		{
		case EventKeyboard::KeyCode::KEY_S:
			nIndex = 0;
			break;
		case EventKeyboard::KeyCode::KEY_D:
			nIndex = 1;
			break;
		case EventKeyboard::KeyCode::KEY_F:
			nIndex = 2;
			break;
		case EventKeyboard::KeyCode::KEY_J:
			nIndex = 3;
			break;
		case EventKeyboard::KeyCode::KEY_K:
			nIndex = 4;
			break;
		case EventKeyboard::KeyCode::KEY_L:
			nIndex = 5;
			break;
		}
	}

따로 키를 길게 누르는 것을 감지하는 명령어는 없기 때문에,  
onKeyPressed 와 onKeyReleased 를 적절히 활용해서 구현해야 합니다.   

내가 내는 문제 : 포트리스처럼 스페이스바를 누르면 게이지가 차오르는 사각형을 만들어 봅시다.  