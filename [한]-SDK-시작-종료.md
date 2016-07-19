###SDK 시작/종료

* NAVER CAFE SDK를 시작/종료하기 위한 메소드에 대하여 기술합니다.



--
**1. StartHome**

네이버카페SDK를 기본 탭(home)으로 실행

static void startHome()

```cpp

   /**
   * home 탭으로 시작.
   */
  cafe::CafeSdk::startHome();
```

--
**2. startNotice**

네이버카페SDK를 공지 탭(notice)으로 실행

static void startNotice()

```cpp

   /**
   * notice 탭으로 시작.
   */
  cafe::CafeSdk::startNotice();
```

--
**3. startEvent**

네이버카페SDK를 이벤트 탭(event)으로 실행

static void startEvent()

```cpp

   /**
   * event 탭으로 시작.
   */
  cafe::CafeSdk::startEvent();
```

--
**4. startMenu**

네이버카페SDK를 메뉴 탭(menu)으로 실행

static void startMenu()

```cpp

   /**
   * menu 탭으로 시작.
   */
  cafe::CafeSdk::startMenu();
```

--
**5. startMenu(특정 게시판)**

네이버카페SDK를 특정 게시판으로 실행

static void startMenu(int menuId)

```cpp

   /**
   * 특정 menu 탭으로 시작.
   */
  cafe::CafeSdk::startMenu(7);
```


--
**6. startProfile**

네이버카페SDK를 프로필 탭(profile)으로 실행

static void startProfile()

```cpp

   /**
   * profile 탭으로 시작.
   */
  cafe::CafeSdk::startProfile();
```


--
**7. startWrite**

네이버카페SDK를 글쓰기 작성 화면으로 실행

static void startWrite(int menuId, std::string subject, std::string text)

```cpp

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   */
  cafe::CafeSdk::startWrite(-1, "subject", "text");
```


--
**8. startImageWrite**

네이버카페SDK를 이미지 첨부 글쓰기 작성 화면으로 실행

static void startImageWrite(int menuId, std::string subject, std::string text, std::string imageUri)

```cpp

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   * @param imageUri 유효한 경로이면 이미지를 첨부하여 글쓰기 화면에 진입합니다.
   */
  cafe::CafeSdk::startImageWrite(6, "subject", "text", imageUri);
```


--
**9. startVideoWrite**

네이버카페SDK를 동영상 첨부 글쓰기 작성 화면으로 실행

static void startVideoWrite(int menuId, std::string subject, std::string text, std::string videoUri);


```cpp

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   * @param videoUri 유효한 경로이면 동영상을 첨부하여 글쓰기 화면에 진입합니다.
   */
  cafe::CafeSdk::startVideoWrite(6, "subject", "text", videoUri);
```