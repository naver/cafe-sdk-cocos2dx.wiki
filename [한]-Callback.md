>해당 기능은 NAVER CAFE SDK 1.4.0 이상부터 지원합니다.

###Callback Listener

* NAVER CAFE SDK에서 제공하는 Callback Listener에 대하여 기술합니다.


--
**콜백 구현 클래스 등록**


static void setCafeListener(CafeListener* listener)

```cpp

   // HelloWorld.cpp
void HelloWorld::init() {
	...
    cafe::CafeSdk::setCafeListener(this);
    ...
}
```


--
**1. 카페SDK 시작**

네이버카페SDK 실행 콜백입니다.

virtual void onCafeSdkStarted()

```cpp

   // SDK 시작 리스너 콜백.
void HelloWorld::onCafeSdkStarted() {
    cafe::CafeSdk::showToast("onCafeSdkStarted");
}
```


--
**2. 카페SDK 종료**

네이버카페SDK 종료 콜백입니다.

virtual void onCafeSdkStopped()

```cpp

   // SDK 종료 리스너 설정.
void HelloWorld::onCafeSdkStopped() {
    cafe::CafeSdk::showToast("onCafeSdkStopped");
}
```


--
**3. 앱스킴**

앱스킴 콜백입니다.(Android)

virtual void onCafeSdkClickAppSchemeBanner(
            const std::string& appScheme)
```cpp

   // 앱스킴 터치 리스너 설정.
void HelloWorld::onCafeSdkClickAppSchemeBanner(const std::string& appScheme) {
    cafe::CafeSdk::showToast(appScheme);
}
```



--
**4. 카페 가입**

카페 가입 콜백입니다.

virtual void onCafeSdkJoined()

```cpp

   // 카페 가입 리스너를 설정.
void HelloWorld::onCafeSdkJoined() {
    cafe::CafeSdk::showToast("onCafeSdkJoined");
}
```

--
**5. 게시글 등록**

게시글 등록 콜백입니다.

virtual void onCafeSdkPostedArticle(int menuId, int imageCount, int videoCount)

```cpp

   /** 게시글 등록 Listener를 설정.
     * @param menuId 게시글이 등록된 menuId
     * @param imageCount 첨부한 image 갯수
     * @param videoCount 첨부한 video 갯수
     **/
void HelloWorld::onCafeSdkPostedArticle(int menuId, int imageCount, int videoCount) {
    cafe::CafeSdk::showToast("onCafeSdkPostedArticle " + StringUtils::format("%d, %d, %d", menuId, imageCount, videoCount));
}
```


--
**6. 댓글 등록**

댓글 등록 콜백입니다.

virtual void onCafeSdkPostedComment(int articleId)

```cpp

   // 댓글 등록 리스너를 설정.
void HelloWorld::onCafeSdkPostedComment(int articleId) {
    cafe::CafeSdk::showToast("onCafeSdkPostedComment " + StringUtils::format("%d", articleId));
}
```


--
>해당 기능은 NAVER CAFE SDK 1.7.0 이상부터 지원합니다.

**7. 투표 완료**

투표 완료 콜백입니다.

투표가 있는 게시글에서 투표를 하였을 시 발생합니다.

virtual void onCafeSdkDidVote(int articleId)

```cpp

   // 투표 완료 리스너를 설정.
void HelloWorld::onCafeSdkDidVote(int articleId) {
    cafe::CafeSdk::showToast("onCafeSdkDidVote " + StringUtils::format("%d", articleId));
}
```


--
>해당 기능은 NAVER CAFE SDK 1.6.0 이상부터 지원합니다.

**8. 위젯 스크린샷 버튼 클릭**

위젯 스크린샷 버튼 클릭 Listener를 등록합니다. [[위젯|[한] 위젯]]을 참조해 주세요.

위젯에서 스크린샷 버튼을 클릭 시에 발생하는 이벤트. 

(해당 이벤트에 스크린샷을 찍는 기능을 넣어야 스크린샷이 동작합니다)


virtual void onCafeSdkWidgetScreenshotClick()
```cpp

  /**
   * 위젯 스크린샷 버튼 클릭 리스너를 설정합니다.
   */
void HelloWorld::onCafeSdkWidgetScreenshotClick() {
    CCSize screenSize = Director::getInstance()->getWinSize();
    RenderTexture* texture = RenderTexture::create(screenSize.width,
            screenSize.height);
    texture->setPosition(Vec2(screenSize.width / 2, screenSize.height / 2));

    texture->begin();
    Director::getInstance()->getRunningScene()->visit();
    texture->end();

    std::string fileName = "captured_image.png";
    if (texture->saveToFile(fileName, Image::Format::PNG)) {
        std::string imageUri = FileUtils::getInstance()->getWritablePath()
                + fileName;
        cafe::CafeSdk::startImageWrite(-1, "", "", imageUri);
    }
}
```


--
>해당 기능은 NAVER CAFE SDK 1.7.0 이상부터 지원합니다.

**9. 녹화 완료**

녹화 완료 콜백입니다.

녹화 완료시 이벤트가 발생합니다.

virtual void onCafeSdkOnRecordFinished(const std::string& fileUrl)

```cpp

  /** 녹화 완료 리스너 등록
   * 동영상 녹화 기능을 사용 할지 결정한다
   *
   * @param uri 동영상이 녹화된 파일 경로에 대한 uri
   */
void HelloWorld::onCafeSdkOnRecordFinished(const std::string& fileUrl) {
    cafe::CafeSdk::startVideoWrite(-1, "", "", fileUrl);
}
```