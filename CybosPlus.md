

- [[CybosPlus 01]]
- [[CybosPlus 02]]
- [[CybosPlus 03 화면생성]]

http://vts.daishin.com/dw/main.asp 에서 모의투자 가입.

![](https://goo.gl/KEOs4W)







---

할일
- 화면 디자인
- 사용 가능 함수들

다른분의 주간 계획표 [출처](http://cafe.naver.com/omoim.cafe)

![](https://goo.gl/Exfg8X)

평일 시간을 주식에 할애 한다.

## 2016.06.07

- [사이보스플러스 C# 활용](http://day-think.tumblr.com/post/114041738206/%EC%82%AC%EC%9D%B4%EB%B3%B4%EC%8A%A4%ED%94%8C%EB%9F%AC%EC%8A%A4-c-%ED%99%9C%EC%9A%A9)
- [1.2 CybosPlus 연결하기](https://wikidocs.net/789)



샘플 프로그램을 실행하면, 계좌비밀번호를 묻는 화면이 나온다. 

![](https://goo.gl/MXyhUS)

프로그램 실행화면

![](https://goo.gl/sBMQGr)


`사이보스 플러스` 로그인

트레이에서 `주문 오브젝트 사용 동의` 선택

샘플소스에서 에러 발생
```cs
//FutureCurr Test
m_FutureCurr.SetInputValue(0, m_FCode.GetData(0, 0)); //최근월물 코드
m_FutureCurr.Received += new DSCBO1Lib._IDibEvents_ReceivedEventHandler(m_FutureCurr_OnReceived);
m_FutureCurr.Subscribe();     
```

[이곳](http://cybosplus.github.io/cpdib_rtf_1_/futurecurr.htm)을 보니 삭제 예정이었다고 함. 따라서 주석처리 하고 진행함. 



![](https://goo.gl/G1A427)

![](https://goo.gl/W91ive)

`사이보스 플러스`에 접속을 해야 파일들이 다운로드 된다.

[대신증권 예수금 은행 이체시 이체 수수료(500원) 절약하는 방법 9](http://ppomppu.co.kr/zboard/view.php?id=tablet&no=40945)

다운로드 센터에 Cybos 5 를 다운 받는다. 

![](https://goo.gl/5emE6I)


보안 프로그램을 참 많이 설치한다. 공인인증서를 받기 위해 로그인 한다. 

다른 증권사 설치화면

![](https://goo.gl/Qt3gIa)


웹 페이지에 접속하면, 프로그램들을 설치하게 된다. 

![](https://goo.gl/J7ArHT)


Cybos에 접속한다. 

![](https://goo.gl/NYtyKu)

필요한 파일들이 다운로드 된다. / COM 이 안보인다. / 로그인을 해야만 하는 것이가.



CybosPlus COM 오브젝트 타입 라이브러리(CpDib, CpUtil)를 추가합니다.
![](http://www.cybos.co.kr/cybosplus/images/vbprgenv.gif)

[샘플 다운로드](http://www.cybos.co.kr/download/cybosplus/cybosplussample.zip)

1. 가입하기
2. 프로그램 설치
3. 인증서 처리
4. 연결
5. 주문/처리

먼저 연결하는 것이 우선 항목이다. 


거래 수수료가 가장 저렴한 대신증권을 선택하였고, 제공하는 CybosPlus를 사용합니다. 

[1) 계좌개설 및 CYBOS5 설치](https://wikidocs.net/3679)

[2) 기초 API 익히기](https://wikidocs.net/2880)

[도움말 다운로드](http://www.cybos.co.kr/download/cybosplus/cybosplushelp.zip)

U-CYBOS(hts) / CybosPlus

주식종목 실시간을 400종목까지 등록가능하고, HTS와 속도차이 없이 수신받을수 있습니다

일반통신(RQ/RP)의 경우는 `15초에 최대 60건수`까지 가능합니다. 일반통신(RQ/RP)은 HTS 고객등급에 따라 차이가 있습니다. 

만일 15초 동안 최대건수를 초과하여 요청하게되면 시세관련 오브젝트는 첫 요청으로부터 15초가 지날 때까지 내부적으로 기다리게 됩니다. 주문관련 오브젝트는 첫 요청으로부터 15초가 지날 때까지 BlockRequest/BlockRequest2/Request의 리턴값을 `4를 리턴`을 하게 됩니다.

A4, A5등급은 15초당 60건을 받다가 계속 최대건수인 60건수를 계속사용하게 되면 "고객님의 계좌등급으로는 많은 시세데이터를 받는데 제한이 있습니다.~" 라는 메시지가 뜨고, 데이타 최대 요청건수는 계속 줄어듭니다.

첫번째, 사용하고 계신 OS환경이 `32bit` 체제인지 확인해 보시기 바랍니다. 사이보스 플러스는 `64bit 운영체제에서는 동작하지 않습니다.` 

두번째,Windows Vista 이상의 버전에서는 사이보스 플러스를 `관리자 모드로 설정`하거나 `실행`하셔야 합니다.





