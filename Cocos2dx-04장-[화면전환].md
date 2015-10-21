- [테스트 코드](https://github.com/kimsin3003/X10/tree/master/study/cocos2d%20%EC%8A%A4%ED%84%B0%EB%94%94/week1)

##0. 화면을 전환하려면?  
-> 새로운(Scene)생성  + Scene에 레이어 및 각종 넣을것들 추가  
-> Scene전환  
  
##1. 새로운 화면 생성  

	//h 파일
	#ifndef __MENU_SCENE_H__
	#define __MENU_SCENE_H__	
	
	#include "cocos2d.h"

	USING_NS_CC;

	class MenuScene : public Layer
	{
	public:

		static Scene* createScene();

		virtual bool init();
	
		CREATE_FUNC(MenuScene);//create함수를 사용할 수 있게 해주는 매크로
	};
	#endif

	//cpp파일
	#include "MenuScene.h"

	Scene* createScene(){
		auto scene = Scene::create(); //씬을 생성한 후
		auto layer = MenuScene::create(); //메뉴처럼 보일 레이어를 생성한다.
		scene->addChild(layer); //씬에 레이어를 추가.

		return scene;
	}

	bool MenuScene::init()
	{
		if(!Layer::init())
			return false;

		//여기에 씬 생성 후 초기화 수행 코드를 넣는다.
		
		return true;
	}

우리가 클래스로 만드는 것은 실제 씬은 아니고, 한 화면처럼 보일 수 있는 레이어이다.  
우리 클래스의 createScene()은 이 레이어를 Scene::create()로 만든 씬에다가 붙이고,  
붙인 씬을 반환한다.

##2. 화면전환
 화면 전환에는 두가지 방법이 있습니다.   
1. pushScene, popScene  
2. replaceScene  

하나씩 살펴봅시다.  


4.2.1. replaceScene  
4.2.2. pushScene, popScene  

4.2.1. replaceScene  
특징:   
새로운 화면을 생성해서 화면을 전환한다.
이때 이전의 화면 클래스는 메모리에서 해제된다.

-> 사용하지 않는 화면을 메모리에서 해제하기 때문에
메모리 효율성이 좋다. 하지만 직전 화면 상태가 유지되지 않고
새롭게 생성된 상태로 보여진다.

사용방법:
Dircector::getIntance()->replaceScene(<전환할 Scene>);

예제  
[CreditScene.h]

	class CreditScene : publicj LayerColor
	{
	public:
		static Scene* createScene();
		
		virtual bool init();
		CREATE_FUNC(CreditScene);
		
		void changeScene(Ref *sender);
	};

[CreditScene.cpp]

	Scene* CreditScene::createScene()
	{
		auto scene = Scene::create();

		auto layer = CreditScene::create();
	
		scene->addChild(layer);

		return scene;
	}