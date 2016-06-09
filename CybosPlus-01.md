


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

`Interop 형식 포함`을 `False` 로 변경합니다. 

![](https://goo.gl/3M2eqe)




