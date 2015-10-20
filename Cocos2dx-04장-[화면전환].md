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

##2. 화면전환
 화면 전환에는 두가지 방법이 있습니다.   
1. pushScene, popScene  
2. replaceScene  

하나씩 살펴봅시다.  