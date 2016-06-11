
Groupbox를 추가한다. (http://www.dotnetperls.com/groupbox-wpf)


http://money.daishin.co.kr/cybosplus/ 에서 도움말 파일을 제공한다. 

[CybosPlusHelp.chm](https://goo.gl/Y0pJdw)

안드로이드 기기에서 chm 파일을 읽기 위해 Chm Reader X 를 설치한다.

![](https://goo.gl/uDRwqq)

정보들을 얻어보자

소스에서 계좌 정보를 얻기 위해서 `CPTRADELib.CpTdUtilClass` 클래스를 사용했다. 

```cs
CPTRADELib.CpTdUtilClass m_TdUtil = new CPTRADELib.CpTdUtilClass();
m_arAccount = (Array)m_TdUtil.AccountNumber;
```

얻을 수 있는 다른 정보들을 확인하기 위해 도움말 파일에서 CpUtil 쪽을 살펴본다. 

![](https://goo.gl/n3Z8ZP)


드라이버 설치 http://www.lg.com/us/lgeai/drivers

모의 계좌에 가입한다. 




