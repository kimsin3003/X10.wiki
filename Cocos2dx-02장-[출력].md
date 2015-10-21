##1. 좌표계와 앵커 포인트

###좌표계  
- 일반적인 좌표계  
![](http://pds22.egloos.com/pds/201207/03/22/c0128122_4ff252fd5e1a0.png)
- cocos2d 좌표계  
![](http://pds22.egloos.com/pds/201207/03/22/c0128122_4ff253918d365.png)  

###앵커포인트
이미지나 텍스트와 같은 객체를 출력할 때 기준이 되는 점을 말한다.
(0,0)일때 맨 왼쪽 아래를 기준으로 하며, (1,1)일 때 맨 오른쪽 위를 기준으로 한다.

##2. 이미지 출력

cocos2d에서 이미지를 출력하려면 Sprite이미지 객체를 만들어서 사용해야한다.  
스프라이트는 이미지와 이미지의 정보를 포함하고 있는 객체이다.

```c++
bool HelloWorld::init()  
{
	if(!Layer::int()){
		return false;
	}
	auto spr = Strprite::create("Icon57.png");//스프라이트 생성
	spr->setAnchorPopint(Point(0.5,0.5));//앵커포인트 설정
	spr->setPosition(Point(100,100));//위치 설정
	this->addChild(spr);

	return true;
}
```

Sprite::create("Icon57.png", Rect(0,0,30,30))와 같이 쓰면, 이미지를 지정한 크기만큼만 출력되게 할 수도 있다.

###create로 객체 생성하기
new로 객체를 생성하면 메모리를 직접 관리해줘야하지만, create로 생성하면 cocos내부에서 관리해주기 때문에 같은 객체를 참조하는 횟수를 체크해서 0이되면 자동으로 제거 된다.(스마트포인터)  
이는 코코스가 제공하는 대부분의 클래스에 동일하게 적용된다.


###addChild
addChild함수에는  
addChild(Node* child)  
addChild(Node* child, int localZorder)  
addChild(Node* child, int localZorder, int tag)  
세가지가 있으며, localZorder는 작을 수록 먼저 그려지게 되는데, 음수이면 부모보다 먼저, 양수이면 부모보다 후에 그려진다.  
tag는 부모에 붙어있는 자식에 특정 번호를 매기는 것이다. getChildByTag()메소드를 통해 부모에서 해당되는 자식의 객체를 받을 수도 있다.  


###이미지, 텍스트 객체 기본 메소드
setScale(): 개채 확대,축소. float를 받으며, 1이상이면 확대, 1 이하이면 축소.  
setRotation(), setRotationX(), setRotationY() : +값은 시계방향으로 회전. -값은 반시계방향 회전.  
setFlippedX(), setFlippedY(): 반전 설정.  
setOpacity(): 투명도 설정. (0~255)  
setVisible(): 화면 출력 여부 설정. bool값을 받는다.  

##3. 텍스트 출력
텍스트를 출력하기 위해서는 Label 객체를 생성해야 한다.  
라벨 역시 스프라이트처럼 텍스트와 텍스트의 위치, 앵커포인트 등의 정보를 함께 가지고 있다.  
다음은 라벨의 종류이다.  

###SystemFont
내장 또는 설치한 ttf를 사용해서 글자를 화면에 출력한다.
```c++
auto label = Label::createWithSystemFont("Hello World", "나눔고딕",34);
label.setPosition(Point(240,160));
this.addChild(label);
```

###TTF
내장된 ttf가 아닌 외부 ttf파일을 사용하고 싶을 때 사용.  
해당 ttf파일을 Resources폴더에 추가한 뒤 사용하면 된다.  
```c++
auto label = Label::createWithSystemFont("Hello World", "nanumgothic.ttf",34);
label.setPosition(Point(240,160));
this.addChild(label);
```

###BMFont
비트맵 이미지로 만든 .png파일과 폰트의 정보를 저장한 .fnt파일을 가지고 글자를 출력한다.  
```c++
auto label = Label::createWithBMFont("bitmapFontChinese.fnt", "Hello World");
label.setPosition(Point(240,160));
this.addChild(label);
```
fnt 파일과 png파일은 이름이 같게 Resourses폴더에 저장되어야한다.  
폰트의 이미지가 비트맵 이미지로 지정되어있기 때문에 따로 폰트이 사이즈를 지정 할 수는 없다.  
또한 한줄로만 표현이 가능하다. 띄어쓰기가 있는 경우에 한해 너비를 지정해서 줄 바꿈을 표현 할 수는 있다.  
```c++
auto label = Label::createWithBMFont("bitmapFontChinese.fnt", "Hello World", TextHAlignment::CENTER, 50); 
```  

##4. 메뉴 버튼 생성
```c++
bool HelloWorld::init()
{
	if(!Layer::init())
	{
		return false;
	}
	auto item_1 = MenuItemImage::create("btn-play-normal.png", "btn-play-selected.png", CC_CALLBACK_1(HelloWorld::menuCallback, this));
	auto item_2 = MenuItemImage::create("btn-hiscores-normal.png", "btn-play-selected.png", CC_CALLBACK_1(HelloWorld::menuCallback, this));
	auto item_3 = MenuItemImage::create("btn-about-normal.png", "btn-play-selected.png", CC_CALLBACK_1(HelloWorld::menuCallback, this));

	auto menu = Menu::create(item_1, item_2, item_3, NULL);
	menu->alignItemsVertically();
	this->addChild(menu);
	
	return true;
}

void HelloWorld::menuCallback(Ref *sender)
{
	CCLOG("menuCallback");
}
```

###메뉴 아이템
1. MenuItemFont:가장 간단히 사용할 수 있는 메뉴 아이템.  
메뉴로 사용 할 텍스트를 직접 입력해서 간단하게 메뉴 아이템을 만들 수 있다.   
2. MenuItemLabel: MenuItemFontdhk 와 거의 동일하며, 다른점은 MenuItemFont는 아이템의 내용을 바로 입력하는 반면, MenuItemLabel은 텍스트를  Label로 만들어서 메뉴 아이템을 만든다. 그래서 폰트의 크기나 생상 등을 지정할 수 있다.  
3. MenuItemImage: 이미지로 메뉴 아이템을 만드는 것으로 평소 이미지와 선택시 이미지를 따로 지정할 수 있다. 또한 비활성화 상태의 이미지도 지정가능하다.  
4. MenuItemSprite: 이미지가 아닌 Sprite로 만든다는 것이 MenuItemImage와 다르며, 그래서 Sprite의 메소드를 사용해 크기, 알파값 등의 변경이 가능.  
5. MenuItemToggle: 이미 생성한 아이템으로 Toggle아이템을 만든다.  