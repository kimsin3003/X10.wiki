움직이는 배경 생성.
```c++
void HelloWorld::initBG()
{
    auto bgLayer = Layer::create();
    this->addchild(bgLayer);

    auto spr_0 = Sprite::create("bg1.png");
    spr_0->setAnchorPoint(Point::ZERO);
    spr_0->setPosition(Point::ZERO);
    bgLayer->addChild(spr_0);

    auto action_0 = MoveBy::create(10.0, Rect(-2000, 0));
    auto action_1 = Place::create(Point::ZERO);
    auto action_2 = Sequence::create(action_0, action_1, NULL);
    auto action_3 = RepeatForever::create(action_2);
    bgLayer->runAction(action_3);
}
```

끊기지 않는 배경을 위해 배경을 추가로 붙인다.
```c++
    auto spr_1 = Sprite::create("bg_1.png", Rect(0,0,480,320));
    spr_1->setAnchorPoint(point::ZERO);
    spr_1->setPosition(Point(2000,0)); --> 
    bgLayer->addChild(spr_1);
```