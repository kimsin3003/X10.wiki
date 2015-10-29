```c++
void HelloWorld::initBG()
{
    auto bgLayer = Layer::create();
    this->addchild(bgLayer);

    auto spr_9 = Sprite::create("bg1.png");
    spr_0->setAnchorPoint(Point::ZERO);
    spr_0->setPosition(Point::ZERO);
    bgLayer->addChild(spr_0);

    auto spr_1 = Sprite::create("bg_1.png", Rect(0,0,480,320)); --> 
    spr_1->setAnchorPoint(point::ZERO);
    spr_1->setPosition(Point(2000,0));
    bgLayer->addChild(spr_1);

    auto action_0 = MoveBy::create("bg1.png", Rect(0,0,480,320));
    auto action_1 = Place::create(Point::ZERO);
    auto action2 = Sequence::create(action_0, action_1, NULL);
    bgLayer->runAction(action_3);
}
```