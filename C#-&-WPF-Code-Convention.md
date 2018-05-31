# Code Convention

## 1. 프로젝트 구성방법  

예) 솔루션 > 폴더 > 프로젝트  

\- 모듈 분해 레이어  
: 어느 수준으로 프로젝트를 나눌지에 대한 고민  

\- 프로젝트명  
: 작명 문제  

## 2. Name casing

\- Pascal case  
: 첫 문자를 대문자로 시작한다. 복합어일 경우 단어 단위로 첫 글자를 대문자, 나머지를 소문자로 표시한다.  

\- 적용 대상  
Type: class, Struct, enum, interface  
public, method, event, delegate, property

예시)
```csharp
public class ClientActivity // class
{
}
 
 
public enum AlarmPriority // enum
{
    Normal, // enum field
    Middle,
    Critical,
}
 
 
public struct ThreadHolder // sturct
{
    public bool IsHolding { get; set; }
}
 
public class Convention
{
    public const string Name = "C# Coding Convention"; // const field
    
    public static int RuleSize = 100; // static field
    
    private void GetClientGuid() // method 
    {
    } 
 
    public string UserName { get; set; } // property 
 
    public event EventHandler OnClosed; // event 
 
    public delegate void Send(Message message); // delegate
}
```
<br>
\- Camel case  
: 첫 문자를 소문자로 시작한다. 복합어일 경우 단어 단위로 첫 글자를 대문자, 나머지를 소문자로 표시한다.  

\- 적용 대상 
member field, local variable, parameter

예)  
```csharp
class Behavior
{
    private float tagWidth; // member field

    public void Add(LogEvent logEvent) // method parameter
    {
        var itemCount = logEvent.Items.Count; // local variable
    }
}
```

## 3. General Naming Conventions  
\- 이해하기 쉬운 단어 사용  
AlignmentHorizontal 보다 HorizontalAlignment 사용.  

\- 일반적으로 흔히 사용하는 단어 사용  
ScrollableX 보다 CanScrollHorizontally  사용.

\- 약자, 약어, 이니셜 사용 금지  
: 약자, 약어는 사용하지 않는다.  
: 반드시 필요하거나 널리 알려진 단어의 경우에 한하여 일부 사용할 수 있다.  
  \- 축약형 사용 시 2글자 일 경우 모두 대문자를 사용한다.  
  \- 2 글자를 초과하는 단어는 변수의 성격에 따라 Pascal / Camel case 를 사용한다.  

예)
```csharp
// avoid
protected string Msg { get; set; }
public Button clkbtn;
private Source src;

// correct
protected string message { get; set; }
public Button ClickButton { get; set; }
private Source _source;


// allow
public class IO
{
}

var orm = ORMapping.Create();
```

<br/><br/>
**\- Generic 의 타입인자는 T 와 같이 한 문자로 사용**  
: 복수 인자, 혹은 클래스의 타인 인자 외 별도의 타입 인자가 필요할 경우는 여러 개를 사용한다.  
이 때 각 타입 인자의 선언은 해당 인자의 성격을 나타내도록 한다.  
예시)

```csharp
// avoid
public class CollectionEx<itm> : List<itm>
{
}

// correct
public class CollectionEx<T> : List<T>
{
}


// avoid
public class PropertySet<T, U>
{
}

// correct
public class PropertySet<TKey, TValue>
{
}
```

**- Class 는 멤버와 행위를 포함하는 명사를 사용한다.**  

예)

```csharp
public class BooleanConverter
{
}

public class PropertyMediator
{
}
```

**- method 는 동사형을 사용한다.**

```csharp
// avoid
private string Address(string address)
{
}

// correct
private string AddAddress(string address)
{
}
```

**- member field, property 는 명사를 사용한다.**  

예)

```csharp
// avoid
private DataTable _ToResult;
public DateTime StartToDate { get; set; }

// correct
private DataTable _resultTable;
public DateTime StartedDate { get; set; }
```

** - Event handler** 
: handler 객체이름 + (On) + event 이름 + 시그니처.  
: Event 형식은 별도의 delegate를 사용하지 않고 EventHandler 혹은 EventHandler<T> 를 사용한다.  
: 별도의 EventArgs가 필요할 경우 custom EventArgs 를 만들어 EventHandler<T> 로 사용한다.  
: Event handler의 시그니처는 EventHandler 선언을 따른다.  
  \- public delegate void EventHandler(object sender, EventArgs e); 기준으로 한다.  
: 시그니처는 (object sender, EventArgs e) 로 고정한다.  
  \- EventArgs e 는 EventArgs 를 상속받아 만든 모든 custom EventArgs 를 포함한다.  

예) 

```csharp
public class CommandManager
{
    public event EventHandler<RedoEventArgs> OnRedo;
 
 
    private void CommandManagerOnRedo(object sender, RedoEventArgs e)  
    {
        // something
    }
}
 
 
// 다른 타입에서 event handling 시
public class Viewer
{
    private CommandManager _commandManager;
 
 
    public Viewer()
    {
        this._commandManager.OnRedo += this.CommandManagerOnRedo;
    }
 
 
    private void CommandManagerOnRedo(object sender, RedoEventArgs e)
    {
        // something
    }
}
```

**- 제거할 필요가 없는 Event handler 는 초기화 지점에서 람다로 선언**  
예)

```csharp
public MainWindow()
{
    // You can use a lambda expression to define an event handler.
    this.Button.Click += (s, e) =>
    {
        MessageBox.Show(((MouseEventArgs)e).Location.ToString());
    };
}
```

## 4. Prefix / Suffix
\- 접두 및 접미 규칙  
: 지정된 형식이나 필드, 특정 이름의 경우 예외적으로 접두 혹은 접미를 사용하여 표현한다.  
Prefix Interface  
\- "I" 접두 사용.  
\- Interface 이름은 "I + interface 이름" 으로 선언.  

예) 
```csharp
public interface IServiceStatus
{
}
 
public interface IModelNameFactory
{
}
```

**Event**  
\- On 접두 사용.  
\- Event 의 이름은 "On + Event 이름 (혹은 과거형)" 으로 선언한다.  

예)  
```csharp
public event EventHandler OnSizeUpdated; 
 
public event EventHandler<DataNotifyEventArg> OnDataNotified; 
 
public event MouseOverHandler OnMouseOver;
```

-------------------------------------------------------------------------------------------------------

## 추가적인 Convention

**- 지역변수 언더바**  
  
```csharp
public class MessageQueue
{
   private TimeSpan _infiniteTimeout;
}
```

**- 지역변수 private**  
 
```csharp
public class MessageQueue
{
   private const int _defaultSize = 10;
}
```

**- Dependency Property의 private field 하단 배치**  
 
```csharp
public bool MultiVisible
{
    get { return _multiVisible; }
    set { _multiVisible = value; this.RaisePropertyChanged(nameof(MultiVisible)); }
}
private bool _multiVisible = false;
```

**- nameof 사용**

```csharp
public bool SingleVisible
{
    get { return _singleVisible; }
    set { _singleVisible = value; this.RaisePropertyChanged(nameof(SingleVisible)); }
}
private bool _singleVisible = false;
```

**- xmlns**  
\- 선언 시 소문자 첫글자를 관습적으로 사용  
\- 의미가 불명확하거나 기 선언된 namespace와 중복되면 Camel case 를 따른다.  

``` xaml
<windows:BaseWindow x:Class="Views.Windows.CommonWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:windows="clr-namespace:Views.Windows"
        xmlns:windowViewModels="clr-namespace:ViewModels.WindowViewModels;assembly=ViewModels"
        xmlns:i="http://schemas.microsoft.com/expression/2010/interactivity"
        xmlns:behaviors="clr-namespace:Views.Behaviors"
        xmlns:converters="clr-namespace:UICommon.Converters;assembly=UICommon"
        mc:Ignorable="d"
		WindowStyle="None"
		AllowsTransparency="False">

</window:BaseWindow>
```

**- UIElement name**  
\- x 접두 사용.  
\- UIElement object의 이름은 "x + Element name" 으로 선언한다.  
\- Style이나 Template은 적용받지 않는다.  

``` xaml
<Grid Margin="0">
    <Border x:Name="xRectangleTitle" BorderThickness="0" Margin="0">
        <Border.Background>
            <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
                <GradientStop Color="#FF515151" Offset="0"/>
                <GradientStop Color="#FF1A1A1A" Offset="1"/>
            </LinearGradientBrush>
        </Border.Background>
    </Border>
    <Button x:Name="xCloseButton" IsCancel="True" HorizontalAlignment="Right" Margin="0,0,4,0" Style="{DynamicResource sButton_Close_ContentPane}" Width="20" Content="Button" Height="18" TabIndex="20" FocusVisualStyle="{DynamicResource ButtonFocusVisual}"/>
    <TextBlock x:Name="xTextBlockTitle" TextWrapping="Wrap" Margin="7,0,24,1" Foreground="#FFA8A8A8" Text="{x:Static About:AboutWindow_Resource.Title}" VerticalAlignment="Center"/>
</Grid>
```

**- xaml attribute 우선 순위 **  
\- Width, Height, Visibility, Style, Command 등...

**- ViewModel**  
\- 특정 View에서 사용하는 ViewModel의 경우 View name + ViewModel  
```csharp
public class AboutControlViewModel : BaseViewModel
{
}
 
public class MapClientControlViewModel : INotifyPropertyChanged
{
}
```

**- 복수형 접미 (e)s**  
\- collection 형식의 변수와 Field 이름은 복수형 접미를 사용한다.  
```csharp
public class PropertyCache
{
    private List<PropertyInfo> _propertyInfos = new List<PropertyInfo>();
    private Dictionary<string, object> _valueCaches = new Dictionary<string, object>();
}
```

**- Enum 복수형 접미 (e)s**  
\- Enum 이름은 복수형 접미를 사용한다.  
\- Enum의 열거형은 의미상으로 복수가 아니면 복수형을 사용하지 않는다.  

```csharp
public enum Fingers
{
    Thumb,
    IndexFinger,
    MiddleFinger,
    RingFinger,
    LittleFinger
}
```
** xaml 주석 **  
\- 주석을 의무적으로 남길 것인가?  
\- 어느 수준까지 남길 것인가?  

``` xaml
<UserControl x:Class="SuaKit.View.Main.Window.AutoSetDialog"
                      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                      xmlns:i="clr-namespace:System.Windows.Interactivity;assembly=System.Windows.Interactivity"
                      xmlns:ie="http://schemas.microsoft.com/expression/2010/interactions"
                      xmlns:sys="clr-namespace:System;assembly=mscorlib"
                      xmlns:cmd="clr-namespace:GalaSoft.MvvmLight.Command;assembly=GalaSoft.MvvmLight.Platform"             
                      xmlns:Controls="http://metro.mahapps.com/winfx/xaml/controls"
                      Height="415"
                      x:Name="window">
    <i:Interaction.Triggers>
        <i:EventTrigger EventName="Loaded">
            <cmd:EventToCommand Command="{Binding LoadedViewCommand}" PassEventArgsToCommand="True" />
        </i:EventTrigger>
    </i:Interaction.Triggers>
    <Grid Width="790">
        <Grid.RowDefinitions>
            <RowDefinition Height="40"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="70"/>
        </Grid.RowDefinitions>

        <TextBlock Text="{Binding CurrentCulture, Converter={StaticResource LocalConverter}, Mode=OneWay,ConverterParameter=351,FallbackValue=Auto Set}" 
                   Style="{StaticResource PopupTitleLabelTextBlockStyle}" VerticalAlignment="Center" HorizontalAlignment="Left" />
        
        <!-- 내용 -->
        <Grid Grid.Row="1">
            <Grid.RowDefinitions>
                <RowDefinition Height="40"/>
                <RowDefinition Height="30"/>
                <RowDefinition Height="280"/>
                <RowDefinition Height="40"/>
                <RowDefinition Height="*"/>
            </Grid.RowDefinitions>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="148" />
                <ColumnDefinition Width="*" />
            </Grid.ColumnDefinitions>

            <!-- 0 Row -->
            <TextBlock Grid.Column="0" Text="{Binding CurrentCulture, Converter={StaticResource LocalConverter}, Mode=OneWay,ConverterParameter=322,FallbackValue=Choose Category}" VerticalAlignment="Center" Style="{StaticResource TitleLabelTextBlockStyle}" />

            <!-- 구분 라디오버튼 -->
            <StackPanel Grid.Column="1" Orientation="Horizontal">
           
            </StackPanel>
            <!-- // 0 Row -->

            <!-- 1 Row -->
            <TextBlock Grid.Row="1" Grid.Column="0" Text="{Binding CurrentCulture, Converter={StaticResource LocalConverter}, ConverterParameter=323,FallbackValue=Ratio Control}" VerticalAlignment="Center" Style="{StaticResource TitleLabelTextBlockStyle}" />

            <Grid Grid.Row="2" Grid.ColumnSpan="2" >
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="375" />
                    <ColumnDefinition Width="25" />
                    <ColumnDefinition Width="375" />
                </Grid.ColumnDefinitions>

                <!-- 가중치 데이터그리드 -->
                <DataGrid Grid.Column="0"
                                    AutoGenerateColumns="False" CanUserAddRows="False"
                                    CanUserDeleteRows="False"
                                    BorderBrush="#525257"
                                    BorderThickness="1"
                                    ScrollViewer.HorizontalScrollBarVisibility="Disabled"
                                    ScrollViewer.VerticalScrollBarVisibility="Auto"
                                    ItemsSource="{Binding RatioListSource.View}">
                    <DataGrid.Columns>

                        <!-- 구분 -->
                        <DataGridTextColumn Header="{Binding CurrentCulture, Converter={StaticResource LocalConverter}, ConverterParameter=287, FallbackValue=Set}" Width="*" IsReadOnly="True"  CanUserSort="False"
                                            ElementStyle="{StaticResource DataGridLeftAlignStyle}"
                                            Binding="{Binding Type}">
                        </DataGridTextColumn>
                    </DataGrid.Columns>
                </DataGrid>
                <!-- // 가중치 데이터그리드 -->

              
            <!-- // 1 Row -->

            <!-- 2 Row -->
            <TextBlock Grid.Row="2" Grid.Column="0" Text="{Binding CurrentCulture, Converter={StaticResource LocalConverter}, ConverterParameter=92,FallbackValue=Status}" />
            <!-- // 2 Row -->
        </Grid>
        <!-- // 내용 -->

        <!-- 하단 버튼 패널 -->
        <StackPanel Grid.Row="2" Orientation="Horizontal" Margin="0,0,15,20" VerticalAlignment="Bottom" HorizontalAlignment="Right">

            <!-- 셔플 -->
            <!--<Button Width="80" Height="30" Margin="0,0,0,0" Command="{Binding ShuffleCommand}" TabIndex="0">
                        <Run Text="{Binding CurrentCulture,Converter={StaticResource LocalConverter}, Mode=OneWay,ConverterParameter=328,FallbackValue=Shuffle}"/>
                    </Button>-->

            <!-- 적용 -->
            <Button x:Name="applyButton" Width="80" Height="30" Margin="0,0,0,0" Command="{Binding ApplyCommand}" TabIndex="0" Style="{StaticResource PopupBaseButtonStyle}" 
                    Content="{Binding CurrentCulture,Converter={StaticResource LocalConverter}, Mode=OneWay,ConverterParameter=174,FallbackValue=Apply}" />

            <!-- 닫기 -->
            <Button Width="80" Height="30" Margin="5,0,0,0" Command="{Binding CloseCommand}" TabIndex="2" Style="{StaticResource PopupBaseButtonStyle}" 
                Content="{Binding CurrentCulture,Converter={StaticResource LocalConverter}, Mode=OneWay,ConverterParameter=295,FallbackValue=Close}"/>
        </StackPanel>
        <!-- // 하단 버튼 패널 -->
    </Grid>
</UserControl>

```

**cs 주석**  
\- summary 필수 ?  
\- 필드 주석 필수 ?  
\- 주석의 수준  

```csharp
/// <summary>
/// Confusion Matrix 구조가 변경되서 마이그레이션이 필요함
/// </summary>
/// <param name="trainInfo"></param>
public void MigrateConfusionMatrix(TrainModel trainInfo)
{
    // 마이그레이션이 필요없으면 리턴
    if (trainInfo.ConfusionMatrixOfTest != null)
    {
        return;
    }

    trainInfo.ConfusionMatrixOfTrain = new ConfusionMatrixModel();
    trainInfo.ConfusionMatrixOfTest = new ConfusionMatrixModel();

    // ### 이전 버전의 Confusion Matrix 값을 가져와서 맵핑해준다.

    // 1) Classification Confusion Matrix
    if (trainInfo.ConfusionMatrixRowHeaders != null)
    {
        trainInfo.ConfusionMatrixOfTest.ConfusionMatrixRowHeaders = trainInfo.ConfusionMatrixRowHeaders;
    }
    if (trainInfo.ConfusionMatrixColumnHeaders != null)
    {
        trainInfo.ConfusionMatrixOfTest.ConfusionMatrixColumnHeaders = trainInfo.ConfusionMatrixColumnHeaders;
    }
    if (trainInfo.ConfusionMatrixValues != null)
    {
        trainInfo.ConfusionMatrixOfTest.ConfusionMatrixValues = trainInfo.ConfusionMatrixValues;
    }

    // 2) Seg Label Confusion Matrix
    if (trainInfo.CmLabelRowHeaders != null)
    {
        trainInfo.ConfusionMatrixOfTest.CmLabelRowHeaders = trainInfo.CmLabelRowHeaders;
    }
    if (trainInfo.CmLabelColumnHeaders != null)
    {
        trainInfo.ConfusionMatrixOfTest.CmLabelColumnHeaders = trainInfo.CmLabelColumnHeaders;
    }
    if (trainInfo.CmLabelMatrixValues != null)
    {
        trainInfo.ConfusionMatrixOfTest.CmLabelMatrixValues = trainInfo.CmLabelMatrixValues;
    }
}
```

**- region 묶음 방식 **  
\- 코드 타입단위  
\- 로직단위  

** 코드를 1줄로 만들지 않는다.**  
: 짧은 문이라도 중괄호를 감싸 표시한다.  
: 식이 줄바꿈 되면 중괄호를 감싸 표시한다.  

```csharp
// avoid
if (isEnable) return;
 
 
foreach(var ch in chennals)
    ch.Address = null;
 
if (ch == 'h')
    Console.WriteLine("h");
else
    Console.WriteLine("no chennal");
 
// correct
if (isEnable)
{
    return;
}
 
foreach(var ch in chennals)
{
    ch.Address = null;
 
}
 
if (ch == 'h')
{
    Console.WriteLine("h");
}
else
{
    Console.WriteLine("no chennal");
}
```

**- for 및 foreach 루프의 루프 변수 형식을 결정하려면 암시적 형식을 사용한다.**
```csharp
var syllable = "ha";
var laugh = "";
for (var i = 0; i < 10; i++) // int i = 0; 대신 var i = 0; 사용.
{
    laugh += syllable;
    Console.WriteLine(laugh);
}
 
  
foreach (var ch in laugh) // char ch 대신 var ch 사용.
{
    if (ch == 'h')
    {
        Console.Write("H");
    }
    else
    {
        Console.Write(ch);
    }
}
```

** - false 표현은 !를 사용하지 않고 == false 를 사용한다. **  
: true 표현은 == true로 사용하지 않고 그냥 원래 변수나 형식을 사용한다.
```csharp
var isEnable = false;
if (isEnable == false) // !isEnable 대신 isEnable == false 사용
{
    Console.WriteLine("Can not control!");
}
 
 
 
 
var selected = true;
if (selected) // true 값은 그냥 변수 그대로 혹은 형식 그대로를 사용한다. (selected == true 로 사용하지 않음)
{
    Console.WriteLine("Item Selected!");
}
```

**- Linq foreach **  
\- foreach를 Linq로 사용한다.  

```csharp
ImageList.ForEachWithIndex((i, item) =>
{
    item.Idx = i;
});
```

**- Command 와 Command Delegate naming **

```csharp

// Command
public RelayCommand<object> ApplyCommand { get; private set; }

// Create Command
ApplyCommand = new RelayCommand<object>(OnApply);

// Command Handler
private void OnApply(object param)
{
}
```

참조:
https://m.blog.naver.com/vactorman/221190520002

