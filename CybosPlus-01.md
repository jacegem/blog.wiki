
Visual Studio에서 프로젝트를 생성합니다. 

MainWindow.xaml 파일에서 button을 추가합니다. 

```xml
    <Grid>
        <Button Name="search" Click="search_Click" Content="Click Here" /> 
    </Grid>
```

클릭 이벤트 코드를 추가합니다. 
```cs
namespace stock_csduck
{
    /// <summary>
    /// MainWindow.xaml에 대한 상호 작용 논리
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }
        
        private void search_Click(object sender, RoutedEventArgs e)
        {

        }
    }
}
```

32비트 빌드로 변경합니다. 

![](https://goo.gl/gDhbDt)

참조를 추가합니다. 

![](https://goo.gl/wZ3Vax)

CP로 시작하는 COM 을 추가합니다. 

![](https://goo.gl/77DwUn)


코드를 삽입합니다. 
```csharp
        //*********************************************************
        DSCBO1Lib.CpFConclusionClass m_CpFConclusion = new DSCBO1Lib.CpFConclusionClass();
        DSCBO1Lib.FutureCurrClass m_FutureCurr = new DSCBO1Lib.FutureCurrClass();
        DSCBO1Lib.FutureMst m_FutureMst = new DSCBO1Lib.FutureMst();

        CPTRADELib.CpTdUtilClass m_TdUtil = new CPTRADELib.CpTdUtilClass();
        CPTRADELib.CpTd6831Class m_6831 = new CPTRADELib.CpTd6831Class();
        CPUTILLib.CpFutureCode m_FCode = new CPUTILLib.CpFutureCode();

        Array m_arAccount;
        //*********************************************************
```

에러가 발생합니다. 

![](https://goo.gl/T05D9B)

참조한 COM의 속성을 확인합니다. 

`Interop 형식 포함`을 `False` 로 변경합니다.  [참고](http://blog.parkheesung.com/2014/07/interop.html)

![](https://goo.gl/3M2eqe)

코드를 작성합니다. 샘플에 있는 소스를 복사하였습니다. 

```cs
    public partial class MainWindow : Window
    {
        //*********************************************************
        DSCBO1Lib.CpFConclusionClass m_CpFConclusion = new DSCBO1Lib.CpFConclusionClass();
        DSCBO1Lib.FutureCurrClass m_FutureCurr = new DSCBO1Lib.FutureCurrClass();
        DSCBO1Lib.FutureMst m_FutureMst = new DSCBO1Lib.FutureMst();

        CPTRADELib.CpTdUtilClass m_TdUtil = new CPTRADELib.CpTdUtilClass();
        CPTRADELib.CpTd6831Class m_6831 = new CPTRADELib.CpTd6831Class();
        CPUTILLib.CpFutureCode m_FCode = new CPUTILLib.CpFutureCode();

        Array m_arAccount;
        //*********************************************************

        public MainWindow()
        {
            InitializeComponent();

            //주문 초기화
            int nRet;
            do
            {
                nRet = m_TdUtil.TradeInit(0);
            } while (nRet != 0);

            //주문이벤트등록
            m_CpFConclusion.Received += new DSCBO1Lib._IDibEvents_ReceivedEventHandler(CpFConclusion_OnReceived);
            m_CpFConclusion.Subscribe();   
        }

        private void CpFConclusion_OnReceived()
        {
            Console.WriteLine("CpFConclusion_OnReceived");
        }

        private void search_Click(object sender, RoutedEventArgs e)
        {
            //계좌번호 얻기                        
            Console.WriteLine(m_TdUtil.AccountNumber.ToString());
            m_arAccount = (Array)m_TdUtil.AccountNumber;
            Console.WriteLine(m_arAccount.GetValue(0));
        }
    }
```

프로그램을 시작하기 위해서는 CybosPlus 에 로그인 되어 있어야 합니다. 

디버깅 모드로 실행하니, Visual Studio가 종료 됩니다. 

[참고](http://wave-n-fractals.com/wordpress/?page_id=173)

디버깅시에 주의해야 할 사항이 있습니다. 

- `관리자 권한으로 실행` :  CybosPlus API를 사용하려면, CybosPlus와 Visual Studio 모두 관리자 권한으로 실행해야 합니다. 

- `메모리 보안 프로그램 사용 해제`: CybosPlus에 로그인을 한 후 디버깅을 시작하면, 아무런 경고나 메세지 없이 Visual Studio가 종료됩니다. CybosPlus 로그인 화면에서 설정을 변경해야 합니다.

설정에 들어갑니다. 

![](https://goo.gl/v7GJKh)

메모리 보안 프로그램 사용을 해제 합니다. 

![](https://goo.gl/7mMgrs)

프로그램을 실행합니다. 

계좌 비밀번호를 입력합니다. 

![](https://goo.gl/xeCCM7)

![](https://goo.gl/4s1ZQD)

버튼을 클릭하면 출력창에, 계좌번호가 출력되는 것을 확인할 수 있습니다. 

![](https://goo.gl/GA66KV)

