[TOC]
# **基础说明**
### 入门

> FMZ量化平台能够做什么？

FMZ(发明者)量化平台(原BotVS)是国内最专业的量化社区，在这里你可以学习、编写、分享、买卖量化策略，在线回测和使用模拟盘模拟交易，运行、公开、围观实盘机器人。支持传统的商品期货与易盛外盘期货, 也支持几乎所有的常用的数字货币交易所。

> 完整的系列教程
   
按顺序学习，教程由浅入深，比较详细。API文档内容完整但相对杂乱，并且不涉及平台使用。因此新手可先学习前两个教程，遇到问题再查阅API文档。[FMZ量化平台使用入门](https://www.fmz.com/bbs-topic/4145),[FMZ量化平台策略编写初级教程](https://www.fmz.com/bbs-topic/4158),[FMZ量化平台策略编写进阶教程](https://www.fmz.com/bbs-topic/4183)。如果倾向于视频教程，FMZ官方提供了[网易云课堂教程数字货币量化交易课程](https://study.163.com/course/courseMain.htm?courseId=1006074239&share=2&shareId=400000000602076)。包含了JavaScript教程、平台使用以及策略编写的完整内容。如果你有编程和交易基础，大约两天即可入门写出简单的策略，没有编程基础的也只需要一两周学习基础的编程知识。如果遇到问题，可以随时到论坛发帖提问，或者发工单，或者在QQ群或者微信群@管理员，一般都会很快解答。

> 可用哪些编程语言实现我的策略？

FMZ支持使用**JavaScript**、**Python**、**C\+\+**、**麦语言**编写策略。[JavaScript快速入门](https://www.fmz.com/bbs-topic/382)，[Python快速入门](https://www.fmz.com/bbs-topic/417)，几种语言中掌握其中一种就足够了。除了支持编写代码方式编写策略，还可以使用可视化模块创建策略。[麦语言（Mylanguage）版本使用文档](https://www.fmz.com/bbs-topic/2569)
   
> 什么是托管者？

**托管者**可以理解为您的交易策略的执行者，负责复杂的数据请求，数据接收，网络链接，日志回传等等工作。托管者运行在您的服务器上，即使FMZ网站出现网络故障，也不影响您的托管者运行。托管者可运行在**Linux**,**Windows**,**mac os**,**android**,**树莓派**等系统上。[托管者页面](https://www.fmz.com/m/add-node),[Linux安装步骤](https://www.fmz.com/bbs-topic/2848)。

> 支持的交易所

|类型||||||
|-|-|-|-|-|-|
| 商品期货 | Futures_CTP, 支持国内所有期货品种 |  |  |  |  |
| 易盛协议 | Futures_Esunny, 支持内盘、外盘期货品种 |  |  |  |  |
| 数字货币现货 | AEX | BHEX | Poloniex | Bibox | BigONE |
|  | Binance | Bit-Z | BitFlyer | BitMax | BitGoGo |
|  | Bitfinex | Bithumb | Zaif | Bitstamp | Bittrex | 
|  | Bizu | CoinBene | CoinEx | FUBT |STEX| 
|  | Coincheck | Coinone | Coinw | DigiFinex | DragonEx |
|  | EXX | FCoin | GateIO | HitBTC | Quoine |
|  | Huobi | KEX | Korbit | Kraken | KuCoin | 
|  | LiveCoin | OKCoin_EN | OKEX (V1版本) | OKEX_V3 (V3版本) | BW |
|  | MXC | ZB | ZBG |  |  |
| 数字货币期货（交割合约）| Futures_BitMEX | Futures_Deribit | Futures_HuobiDM | Futures_OKCoin (V1版本) | Futures_OKEX_V3 (V3版本) |
| 数字货币期货（永续合约）| Futures_BitMEX | Futures_Deribit | Futures_GateIO | Futures_OKEX_V3 | Futures_BFX |
|  | Futures_Bibox | Futures_Coinbene | Futures_Binance | Futures_BitZ | Futures_FMex |
| 数字货币现货模拟交易所 | WexApp |  |  |  |  |
| 数字货币现货杠杆交易所 | OKEX_V3 | Huobi pro | FCoin | ZB | Binance(币安) |
|  | Bibox |  |  |  |  |

### 回测系统

> 什么是回测系统，有什么用？

当您完成一个策略的量化工作后，怎么才能知道您这个策略的逻辑、策略收益方向等基本情况，赚钱不赚钱？当然我们不能直接拿真金白银人民币去交易市场上跑策略，我们可以用历史数据来测试您的策略，看看您的策略在历史数据中盈利如何，是亏钱还是赚钱。[如何使用回测系统](https://files.quantinfo.com/JC/1-3-1.mov.mp4?fmz)。

> 回测系统的数据准确么，结果可信么?

FMZ将回测分为实盘级和模拟级，实盘级完全按照完整的历史数据回测，模拟级生成每隔一段时间的k线来进行回测，两者都是根据真实历史数据回测的，但实盘级数据更精准，结果更加可信。[FMZ回测机制说明](https://www.fmz.com/digest-topic/4009)。但是回测仅仅是策略在历史数据下的表现，历史数据并不能完全代表将来的行情，历史行情可能重演，也可能飞出黑天鹅。所以对待回测结果要理性、客观看待。
    
> 不同语言策略回测时应注意的问题：
   
**JavaScript** 和 **C\+\+** 策略，回测是在浏览器端进行，实盘机器人或者模拟盘机器人（即BotVS这个模拟盘）运行不用安装任何其它软件、库或模块。**Python**回测是在托管者上进行，可以在发明者量化的公共服务器上回测，也可以在用户自己的托管者上回测。实盘和回测都依赖托管者所在系统上安装的**Python**，如果需要使用一些库，需要自行安装（公共服务器上只支持常用的库）。使用**Python**编写的策略时，如果托管者所在系统环境同时安装了**Python2**和**Python3**，可以在策略开始第一行设置策略运行时启动的Python版本。如``#!python3``,``#!python2``
      
> 回测系统中的数据

FMZ平台回测分模拟级回测和实盘级回测两种。模拟级回测根据底层K线周期生成模拟的tick，每个底层K线周期上将生成14个回测时间点，而实盘级则是真实收集的tick，大约几秒就有一次，数据量很大，回测速度慢，因此不能回测特别长的时间。FMZ的回测机制可以使策略在一根K线上交易多次，避免了只能收盘价成交的情况，更加精准又兼顾了回测速度。具体的说明可参考，[链接](https://www.fmz.com/digest-topic/4009)。
[支持自定义数据源](#自定义数据源-DataSource)。

#### 模拟级别

模拟级别回测是按照回测系统的底层K线数据，按照一定算法在给定的底层K线Bar的最高价、最低价、开盘价、收盘价的数值构成的框架内，模拟出ticker数据插值到这个Bar的时间序列中（该Bar的周期中从开始到结束，的时间序列就是模拟出的ticker数据）。
[发明者量化模拟级别回测机制说明](https://www.fmz.com/bbs-topic/662)。

#### 实盘级别

实盘级别回测是真实的ticker级别数据在Bar的时间序列中。对于基于ticker级别数据的策略来说，使用实盘级别回测更贴近真实。实盘级别回测，ticker是真实记录的数据，并非模拟生成。支持深度数据、市场成交记录数据回放,支持自定义深度，支持分笔数据。实盘级别回测数据最大支持50MB，在数据上限内不限制回测时间范围，如果需要尽可能增大回测时间范围，可以降低深度档位数值设置，不使用分笔数据以增加回测时间范围。调用```GetDepth```、```GetTrades```函数获取回放行情数据。在时间轴上某个行情数据时刻，调用 ```GetTicker``` , ```GetTrades``` , ```GetDepth``` , ```GetRecords``` ，不会多次推动时间在回测时间轴上移动（不会触发跳到下一个行情数据时刻）。对于以上某个函数重复调用，将推动回测时间在回测时间轴上移动（跳到下一个行情数据时刻）。回测时使用实盘级别回测不宜选择过早时间，可能过早时间段没有实盘级别数据。
实盘级别回测目前支持**商品期货**、**币安**、**OKEX**。

#### 回测页面快捷键

- 策略编辑页面和策略回测页面切换的快捷键

  ![](https://www.fmz.com/upload/asset/173d8d19fe34047e4cf4.png) 

  使用```Ctrl + e```键，切换回测页面和策略编辑页面，按住```Ctrl```键后，单按```e```键。

- 策略保存的快捷键

  ![](https://www.fmz.com/upload/asset/16eed7f6369526c16c5b.png)

  使用```Ctrl + s```键，保存策略。

- 启动回测的快捷键

  ![](https://www.fmz.com/upload/asset/174c9221398c0dda95fe.png)

  使用```Ctrl + r```键，启动回测。

# **代码说明**
### 经典策略框架

```main()```为入口函数。
```onexit()```为正常退出扫尾函数，最长执行时间为5分钟，可以不声明，如果超时会报错**interrupt**错误。
```onerror()```为异常退出函数，最长执行时间为5分钟，可以不声明，Python语言编写的策略不支持该函数。
```init()```为初始化函数，策略程序会在开始运行时自动调用，可不声明。
    
- 说明：
  - 1、回测系统不支持```onerror()```。
  - 2、在实盘或者**wexApp**模拟盘中，先触发了```onerror()```函数后，就不会再触发```onexit()```函数。
  - 3、注意在**JavaScript**，**Python**，**C\+\+** 语言编写的策略中，需要在策略主循环中调用Sleep函数，回测用于控制回测时间序列回溯速度。实盘用于控制策略轮询时间间隔，从而控制访问交易所API接口的频率。由于用于商品期货的策略是事件驱动（行情数据是推送过来的），商品期货的策略可以不写```Sleep```函数。
  - 4、[参考范例](#托管者已经定义的功能函数)

- 入口函数```main()```的说明：
    
  获取机器人ID
  ```javascript
  function main(robotId) {                // main函数可以接收一个参数（参数名可以自定义，比如：robotId），接收传来的机器人ID，让策略可以获取
                                          // 当前机器人的ID
      Log("当前机器人ID：", robotId)
  }
  ```
    
- 数字货币策略基本框架范例：
    
  ```javascript
  function onTick(){
      //在这里写策略逻辑，将会不断调用。
  }
  function main(){
      while(true){
          onTick();
          Sleep(60000);                   // Sleep函数主要用于数字货币策略的轮询频率控制，防止访问交易所API接口过于频繁
      }
  }
  ```

  举个最简单的例子，如果我想每隔1秒种就在交易所挂一个价格为100，数量为1的买单，可以这么写:
  ```javascript
  function onTick(){
      exchange.Buy(100,1);
  }
  function main(){
      while(true){
          onTick();
          Sleep(1000);                    // 暂停多久可自定义，单位为毫秒（1秒=1000毫秒）
      }
  }
  ```
    
- 经典的商品期货策略架构：
  
  ```javascript
  function main(){
      while(true){
          if(exchange.IO("status")){
              exchange.SetContractType("MA000")
              var ticker = exchange.GetTicker()
              Log("MA000 ticker:", ticker)
              LogStatus(_D(), "已经连接CTP ！")
          } else {
              LogStatus(_D(), "未连接CTP ！")
          }
      }
  }
  ```

### 全局常量、数据结构
    
#### 全局常量 
    
- exchange
    
  可视为一个交易所对象，默认为策略参数中添加的第一个交易所，所有与交易所的数据交互，都通过这个对象里面的函数实现。
    
  - 回测添加交易所对象
      
    ![](https://dn-filebox.qbox.me/bbf3d25fc0e0f4d7a48f2bcf2bea22ed4dbcff2f.png)
    
  - 实盘机器人页面添加交易所对象
    
    ![](https://dn-filebox.qbox.me/736da13869ba0ece266c03ac14a06dbe7dcaf77d.png)
    
- exchanges

  ```exchange```的数组，包含多个交易所对象，```exchanges[0]```即是```exchange```。
        
  ![](https://dn-filebox.qbox.me/2c364559d7bfa6efd90f3d4e4904ac2ba40c862f.png)

- 常量

  * 订单状态
    ```Order```结构中的```Status```属性。
    
    |常量名|定义|值|
    |:-|:-|:-|
    |ORDER_STATE_PENDING|未完成|0|
    |ORDER_STATE_CLOSED|已经完成|1|
    |ORDER_STATE_CANCELED|已经取消|2|
    |ORDER_STATE_UNKNOWN|未知状态（其它状态）|3|
    **ORDER_STATE_UNKNOWN**状态，可以调用```exchange.GetRawJSON()```获取原始订单状态信息，查询交易所文档，查看具体描述。

  * 订单买卖类型。
    ```Order```结构中的```Type```属性。
    
    |常量名|定义|值|
    |:-|:-|:-|
    |ORDER_TYPE_BUY|买单|0|
    |ORDER_TYPE_SELL|卖单|1|

  * 仓位类型
    ```Position```结构中的```Type```属性。
    
    |常量名|定义|值|
    |:-|:-|:-|
    |PD_LONG|多头仓位(CTP用closebuy_today平仓)|0|
    |PD_SHORT|空头仓位(CTP用closesell_today平仓)|1|
    |PD_LONG_YD|昨日多头仓位(用closebuy平)|2|
    |PD_SHORT_YD|昨日空头仓位(用closesell平)|3|

  * 期货开平仓方向
    ```Order```结构中的```Offset```属性。
    
    |常量名|定义|值|
    |:-|:-|:-|
    |ORDER_OFFSET_OPEN|开仓的订单|0|
    |ORDER_OFFSET_CLOSE|平仓的订单|1|

 - 策略参数

   在策略代码中，在策略界面上设置的策略参数，是以全局变量形式体现，**JavaScript**语言中可以直接访问策略界面上设置的参数数值或者修改，**python**策略中修改全局变量时需要使用```global```关键字。
   在设置策略参数时，可以使用```@```符号来控制参数显示依赖。
   如图：

   ![](https://dn-filebox.qbox.me/8676841d45db8872d6a2f3c608f7e6351c32885e.png)

   第一个参数名称为**test1**，参数类型是下拉框，并且有三个选项，下拉框中每个选项对应的索引是0,1,2，**test1**在代码中是全局变量，值为**选项索引**，可以直接访问。第二个参数名称为**test2**，参数类型是数值型，参数名后```@test1==2```的意思是，该参数**test2**显示或者隐藏是基于**test1**的，**test1**这个变量值等于2的时候（即下拉框选择第三个选项，因为第三个选项的索引是2），```test1 == 2```为真，则显示**test2**。否则隐藏**test2**这个参数。

   如图：

   ![](https://dn-filebox.qbox.me/82e858182b2075131ec77b86a7a5379a7ca8a040.png)

   ![](https://dn-filebox.qbox.me/56560fcdf6974d9b86c1d7b646a143721cc04839.png)

#### 数据结构
      
部分函数会附带在调用时请求返回的原始JSON信息，该原始JSON数据储存在返回对象的**Info**属性中，以下是各个数据结构的主要属性描述。
      
##### Trade

获取所有交易历史(非自己),由```exchange.GetTrades()```函数返回。

```javascript
{
    Time    : 1567736576000, // 时间(Unix timestamp 毫秒)
    Price   : 1000,          // 价格
    Amount  : 1,             // 数量
    Type    : 0              // 订单类型,参考常量里的订单类型,0即为ORDER_TYPE_BUY，ORDER_TYPE_BUY的值为0
}
```
        
##### Ticker

市场行情由```exchange.GetTicker()```函数返回。

```javascript
{
    Info    : {...},         // rest Request 请求交易所接口后，交易所接口应答的原始数据。
    High    : 1000,          // 最高价
    Low     : 500,           // 最低价
    Sell    : 900,           // 卖一价
    Buy     : 899,           // 买一价
    Last    : 900,           // 最后成交价
    Volume  : 10000000,      // 最近成交量
    Time    : 1567736576000  // 毫秒级别时间戳
}
```
      
##### Record

标准OHLC结构,用来画K线和指标分析用的，由```exchange.GetRecords()```函数返回此结构数组。

```
{
    Time    : 1567736576000,    // 一个时间戳,精确到毫秒，与Javascript的new Date().getTime()得到的结果格式一样
    Open    : 1000,             // 开盘价
    High    : 1500,             // 最高价
    Low     : 900,              // 最低价
    Close   : 1200,             // 收盘价
    Volume  : 1000000           // 交易量
}
```

##### Order

订单结构，由```exchange.GetOrder()```，```exchange.GetOrders()```函数返回。

```
{
    Info        : {...},            // rest Request 请求交易所接口后，交易所接口应答的原始数据
    Id          : 123456,           // 交易单唯一标识
    Price       : 1000,             // 下单价格
    Amount      : 10,               // 下单数量
    DealAmount  : 10,               // 成交数量
    AvgPrice    : 1000,             // 成交均价，注意，有些交易所不提供该数据，不提供的设置为0
    Status      : 1,                // 订单状态,参考常量里的订单状态ORDER_STATE_CLOSED
    Type        : 0,                // 订单类型,参考常量里的订单类型ORDER_TYPE_BUY
    Offset      : 0                 // 数字货币期货和商品期货的订单数据中，订单的开平仓方向，ORDER_OFFSET_OPEN为开仓，ORDER_OFFSET_CLOSE为平仓方向
}
```

##### MarketOrder

市场深度单，即```exchange.GetDepth()```返回数据中**Bids**、**Asks**数组中的元素的数据结构。

```
{
    Price   : 1000,   // 价格
    Amount  : 1       // 数量
}
```
        
##### Depth

市场深度,由```exchange.GetDepth()```函数返回。

```
{
    Asks    : [...],          // 卖单数组,MarketOrder数组,按价格从低向高排序
    Bids    : [...],          // 买单数组,MarketOrder数组,按价格从高向低排序
    Time    : 1567736576000   // 毫秒级别时间戳
}
```
        
##### Account

账户信息，由```exchange.GetAccount()```函数返回。

```
{
    Info            : {...},  // rest Request 请求交易所接口后，交易所接口应答的原始数据。
    Balance         : 1000,   // 余额(人民币或者美元,在Poloniex交易所里ETC_BTC这样的品种,Balance就指的是BTC的数量,Stocks指的是ETC数量)
    FrozenBalance   : 0,      // 冻结的余额
    Stocks          : 1,      // BTC/LTC数量,数字货币现货为当前可操作币的余额(去掉冻结的币),数字货币期货的话为合约当前可用保证金(传统期货无此属性)
    FrozenStocks    : 0       // 冻结的BTC/LTC数量(传统期货无此属性)
}
```
        
##### Position

期货交易中的持有仓位信息，由```exchange.GetPosition()```函数返回此结构数组。

```
{
    Info            : {...},      // rest Request 请求交易所接口后，交易所接口应答的原始数据
    MarginLevel     : 10,         // 杆杠大小
    Amount          : 100,        // 持仓量，OKEX合约交易所，表示合约的份数(整数且大于1，即合约张数)
    CanCover        : 100,        // 可平量,只有股票有此选项,表示可以平仓的数量(股票为T+1)今日仓不能平
    FrozenAmount    : 0,          // 仓位冻结量
    Price           : 10000,      // 持仓均价
    Profit          : 0,          // 持仓浮动盈亏(数据货币单位：BTC/LTC,传统期货单位:RMB,股票不支持此字段,注:OKEX合约全仓情况下指实现盈余,并非持仓盈亏,逐仓下指持仓盈亏)
    Type            : 0,          // PD_LONG为多头仓位(CTP中用closebuy_today平仓),PD_SHORT为空头仓位(CTP用closesell_today)平仓,(CTP期货中)PD_LONG_YD为咋日多头仓位(用closebuy平),PD_SHORT_YD为咋日空头仓位(用closesell平)
    ContractType    : "quarter",  // 商品期货为合约代码,股票为'交易所代码_股票代码',具体参数SetContractType的传入类型
    Margin          : 1           // 仓位占用的保证金
}
```

### 行情API
以下函数均可通过```exchange```或```exchanges[0]```对象调用，例如：```exchange.GetTicker();```或```exchanges[0].GetTicker();```返回市场行情。
    
**带有网络访问的API函数调用的重要提示：**
在调用任何访问交易所接口的API函数时（如```exchange.GetTicker()```、```exchange.Buy(Price, Amount)```、```exchange.CancelOrder(Id)```等）都有可能由于各种原因导致访问失败。所以要对这些函数的调用做容错处理，举例:```exchange.GetTicker()```获取行情数据函数可能由于，交易所服务器问题，网络传输问题等。导致```exchange.GetTicker()```函数返回值为```null```，这时就要对```exchange.GetTicker()```的调用做容错处理。
      
JavaScript范例：
```javascript
var ticker = exchange.GetTicker()
if(ticker == null){
    // 重试，或者其它处理逻辑。
}
```

另外，对于策略的容错性能测试，FMZ专门在回测中增加了独有的容错模式回测。回测系统可以根据设置的参数随机给一些实盘时会发生网络访问的API调用返回一些失败调用时的返回值。可以快速初步检测程序在实盘中的健壮性。

如图：
![](https://dn-filebox.qbox.me/daff1f847aa3e9b19a97d8a5d751acfdd38c83b4.png)
    
#### exchange.GetTicker()

```exchange.GetTicker()```，获取市场当前行情，返回值:```Ticker```结构体。

- [```Ticker```结构体](#Ticker)

JavaScript范例：
```javascript
function main(){
    var ticker = exchange.GetTicker();
    Log("High:", ticker.High, "Low:", ticker.Low, "Sell:", ticker.Sell, "Buy:", ticker.Buy, "Last:",
        ticker.Last, "Volume:", ticker.Volume);
}
```

商品期货策略实盘时，如果没有行情推送过来时，```exchange.GetTicker()```函数会阻塞，等待行情推送。
```exchange.GetDepth()```、```exchange.GetTrades()```、```exchange.GetRecords()```同理。如果不希望阻塞，可以使用**切换行情模式**：

- exchange.IO("mode", 0)
  立即返回模式,如果当前还没有接收到交易所最新的行情数据推送,就立即返回旧的行情数据,如果有新的数据就返回新的数据。

- exchange.IO("mode", 1)
  缓存模式(默认模式),如果当前还没有收到交易所最新的行情数据(同上一次接口获取的数据比较),就等待接收然后再返回,如果调用该函数之前收到了最新的行情数据,就立即返回最新的数据。

- exchange.IO("mode", 2)
  强制更新模式,进入等待一直到接收到交易所下一次的最新推送数据后返回。

#### exchange.GetDepth()

```exchange.GetDepth()```，获取交易所订单薄。返回值:```Depth```结构体。

```Depth```结构体包含两个结构体数组，分别是```Asks[]```和```Bids[]```，Asks和Bids包含以下结构体变量:

|数据类型|变量名|说明|
|-|-|-|
|number|Price|价格|
|number|Amount|数量|

- [```Depth```结构体](#Depth)

例如我想获取当前卖二价，可以这么写代码:

JavaScript范例：
```javascript
function main(){
    var depth = exchange.GetDepth();
    var price = depth.Asks[1].Price;
    Log("卖二价为:", price);
}
```

**商品期货实盘时需要注意：**
涨停时，卖单卖一的价格是涨停价格，订单量是0，跌停时，买单买一的价格是跌停价格，订单量是0。通过判断买一、卖一的订单量数量，可以判断出是否涨跌停。
    
#### exchange.GetTrades()

```exchange.GetTrades()```，获取交易所交易历史（非自己）。返回值:```Trade```结构体数组。部分交易所不支持，具体返回的数据是多少范围内的成交记录，因交易所而定，需要根据具体情况处理。

- [```Trade```结构体](#Trade)

JavaScript范例：
```javascript
// 在模拟回测中数据为空，必须实盘才有交易历史
function main(){
    var trades = exchange.GetTrades();
    Log("id:", trades[0].Id, "time:", trades[0].Time, "Price:", trades[0].Price, "Amount:", trades[0].Amount,
        "type:", trades[0].Type);
}
```

#### exchange.GetRecords()

```exchange.GetRecords(Period)```，返回一个K线历史,K线周期在创建机器人时指定，如果在调用```exchange.GetRecords()```函数时指定了参数，获取的就是按照该参数周期的K线数据，如果没有参数，按照机器人参数上设置的K线周期或者回测页面设置的K线周期返回K线数据。参数值:**PERIOD_M1**指1分钟,**PERIOD_M5**指5分钟,**PERIOD_M15**指15分钟,**PERIOD_M30**指30分钟,**PERIOD_H1**指1小时,**PERIOD_D1**指一天。返回值:Record结构体数组。K线数据，会随时间累积，最多累积到2000根，然后会更新加入一根，同时删除一根最早时间的K线柱（如队列进出）。部分交易所没有提供K线接口，托管者实时收集数据生成K线。

- [```Record```结构体](#Record)

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_H1);
    Log("第一根k线数据为，Time:", records[0].Time, "Open:", records[0].Open, "High:", records[0].High);
    Log("第二根k线数据为，Time:", records[1].Time ,"Close:", records[1].Close);
    Log("当前K线（最新）", records[records.length-1] ,"上一根K线", records[records.length-2]);
}
```

注意：
```exchange.GetRecords()```函数获取K线数据有2种情况：

- 1、交易所提供了K线数据接口，这种情况，获取的数据是交易所直接返回的数据。

- 2、交易所没有提供K线数据接口，FMZ底层在每次用户调用```exchange.GetRecords()```时获取交易所最近成交记录，即```exchange.GetTrades()```函数，合成K线数据。

详细参见帖子：[交易所API特殊问题汇总](https://www.fmz.com/bbs-topic/812)

C++语言如果要自己构造K线数据有以下代码范例：

```c++
#include <sstream>
void main() { 
    Records r;
    r.Valid = true;
    for (auto i = 0; i < 10; i++) {
        Record ele;
        ele.Time = i * 100000;
        ele.High = i * 10000;
        ele.Low = i * 1000;
        ele.Close = i * 100;
        ele.Open = i * 10;
        ele.Volume = i * 1;
        r.push_back(ele);
    }
    Log(r);                      // 输出显示：Records[10]
    auto ma = TA.MA(r,10);       
    Log(ma);                     // 输出显示：[nan,nan,nan,nan,nan,nan,nan,nan,nan,450]
}
```

#### exchange.GetRawJSON()

```exchange.GetRawJSON()```，返回最后一次**REST API**请求返回的原始内容(字符串),可以用来自己解析扩展信息。返回值:string类型，只在实盘环境下有效。

JavaScript范例：
```javascript
function main(){
    exchange.GetAccount(); 
    var obj = JSON.parse(exchange.GetRawJSON());
    Log(obj);
}
```

#### exchange.GetRate()

```exchange.GetRate()```，返回交易所使用的流通货币与当前显示的计价货币的汇率, 返回1表示禁用汇率转换。返回值:number类型。

注意：
* 如果没有调用```exchange.SetRate()```设置过转换汇率，```exchange.GetRate()```默认返回的汇率值是1，即当前显示的计价货币没有发生过汇率转换。
* 如果使用```exchange.SetRate()```设置过一个汇率值，例如7，那么当前```exchange```这个交易所对象代表的交易所的流通货币的行情、深度、下单价格等等所有价格信息，都会被乘以设置的汇率7，进行转换。
* 例如```exchange```是以美元为计价货币的交易所，调用```exchange.SetRate(7)```后，机器人所有价格都会被乘7转换成接近CNY的价格。此时使用```exchange.GetRate()```获取的汇率值就是7。

#### exchange.GetUSDCNY()

```exchange.GetUSDCNY()```，返回美元最新汇率(yahoo提供的数据源)或OKEX期货合约使用的美元汇率，返回值:number类型。

注意：
* 当交易所对象```exchange```为**非OKEX期货交易所对象**时：返回的是yahoo提供的美元汇率。
* 当交易所对象```exchange```为**OKEX期货交易所对象**时：返回的是OKEX交易所设定的美元汇率，可能和yahoo提供的数据，或者一些外汇数据上的美元汇率不一致。

#### 切换行情模式

- ```exchange.IO("websocket")```
  
  切换行情通信协议到websocket(默认为rest),切换之后获取行情的方式会改变,```exchange.GetTicker()```和```exchange.GetDepth()```将会切换为**websocket**协议来更新,由原来的主动获取行情数据变为被动获取行情数据，目前只支持火币交易所。
  
- ```exchange.IO("mode", 0)```
  立即返回模式,如果当前还没有接收到交易所最新的行情数据推送,就立即返回旧的行情数据,如果有新的数据就返回新的数据。
  
- ```exchange.IO("mode", 1)```
  缓存模式(默认模式),如果当前还没有收到交易所最新的行情数据(同上一次接口获取的数据比较),就等待接收然后再返回,如果调用该函数之前收到了最新的行情数据,就立即返回最新的数据。
  
- ```exchange.IO("mode", 2)```
  强制更新模式,进入等待一直到接收到交易所下一次的最新推送数据后返回。
  
如果想第一时间获取最新的行情可以切换到websocket后不Sleep的立即检测数据,```exchange.GetTicker()```,```exchange.GetDepth()```用缓存模式进行工作,如：
JavaScript范例：
```javascript
exchange.IO("websocket");
while (true) {
  Log(exchange.GetTicker());
}
```

### 交易API
以下函数均可通过```exchange```或```exchanges[0]```对象调用，例如：```exchange.Sell(100, 1);```在交易所下一个价格为100，数量为1的买单。

#### exchange.Buy(Price, Amount)

```exchange.Buy(Price, Amount)```，下买单,返回一个订单ID。参数值：price为订单价格，number类型，Amount为订单数量，number类型。返回值：string类型或数值类型（具体类型根据各个交易所返回类型而定）。

返回订单编号，可用于查询订单信息和取消订单。

JavaScript范例：
```javascript
function main() {
    var id = exchange.Buy(100, 1);
    Log("id:", id);
}
```

- 市价单
  
  注意：需要交易所的下单接口，支持市价单（下单类型为买单时，下单量参数为计价币为单位的金额），数字货币期货市价单方式下单，下单量参数单位为：合约张数。回测系统不支持期货市价单，实盘少数交易所不支持市价单接口。
  
  JavaScript范例：
  ```javascript
  // 例如交易对：ETH_BTC ，市价单买入
  function main() {
      exchange.Buy(-1, 0.1)    // 下市价单买入，买入0.1个BTC（计价币）金额的ETH币。
  }
  ```

  - 市价单特殊情况的交易所说明：
    Binance(币安)交易所的市价单，下单量参数不是金额，是交易币（标的物币种）的币数。

#### exchange.Sell(Price, Amount)

```exchange.Sell(Price, Amount)```，下卖单，返回一个订单ID。参数值：price为订单价格，number类型，Amount为订单数量，number类型。返回值：string类型或数值类型（具体类型根据各个交易所返回类型而定）。

返回订单编号，可用于查询订单信息和取消订单。

JavaScript范例：
```javascript
function main(){
    var id = exchange.Sell(100, 1);
    Log("id:", id);
}
```

- 市价单

  注意：需要交易所的下单接口，支持市价单。（下单类型为卖单时，下单量参数为卖出的操作币个数），数字货币期货市价单方式下单，下单量参数单位为：合约张数。回测系统不支持期货市价单，实盘少数交易所不支持市价单接口。
  
  JavaScript范例：
  ```javascript
  // 例如交易对：ETH_BTC,市价单卖出
  function main() {
      exchange.Sell(-1, 0.2)   // 注意：下市价单卖出，卖出0.2个ETH。
  }
  ```

#### exchange.CancelOrder(Id)

```exchange.CancelOrder(orderId)```，取消某个订单，参数值：**orderid**为订单编号，string类型或数值类型（具体类型根据各个交易所下单时返回类型而定），返回值：bool类型。

返回操作结果，true表示取消订单请求发送成功，false取消订单请求发送失败（只是发送请求成功，交易所是否取消订单最好调用```exchange.GetOrders()```查看）。
JavaScript范例：
```javascript
function main(){
    var id = exchange.Sell(99999, 1);
    exchange.CancelOrder(id);
}
```

FMZ的API函数，可以产生日志输出的函数比如```Log(...)```,```exchange.Buy(Price, Amount)```,```exchange.CancelOrder(Id)```等都可以在必要参数后跟一些附带输出参数，比如：```exchange.CancelOrder(orders[j].Id, orders[j])```这样就是在取消```orders[j]```这个订单时，附带输出这个订单信息。

#### exchange.GetOrder(Id)

```exchange.GetOrder(orderId)```，根据订单号获取订单详情，参数值:**orderid**为要获取的订单号，string类型或数值类型。（具体类型根据各个交易所返回类型而定）返回值:```Order```结构体。
（部分交易所不支持）

- [```Order```结构体](#Order)
- ```AvgPrice```，成交均价（有些交易所不支持该字段，不支持则设置0）。

JavaScript范例：
```javascript
function main(){
    var id = exchange.Sell(99999, 1);
    var order = exchange.GetOrder(id);            // 参数id为订单号码，需填入你想要查询的订单的号码
    Log("Id", order.Id, "Price:", order.Price, "Amount:", order.Amount, "DealAmount:",
        order.DealAmount, "Status:", order.Status, "Type:", order.Type);
}
```

#### exchange.GetOrders()

```exchange.GetOrders()```，获取所有未完成的订单。返回值:```Order```结构体数组。
order结构体可参考```exchange.GetOrder()```函数说明。

JavaScript范例：
```javascript
function main(){
    exchange.Sell(99999, 1);
    exchange.Sell(88888, 1);
    var orders = exchange.GetOrders();
    Log("未完成订单一的信息,ID:", orders[0].Id, "Price:", orders[0].Price, "Amount:", orders[0].Amount,
        "DealAmount:", orders[0].DealAmount, "type:", orders[0].Type);
    Log("未完成订单二的信息,ID:", orders[1].Id, "Price:", orders[1].Price, "Amount:", orders[1].Amount,
        "DealAmount:", orders[1].DealAmount, "type:", orders[1].Type);
}
```

```exchange.GetOrders()```函数获取的是当前设置的**交易对**或者**OKEX合约**的未完成挂单信息。

JavaScript范例：
```javascript
// 测试OKex合约交易，GetOrders获取的是否是所有未完成合约订单
function main(){
    // 下一个当周的买单，价格减去50保证不会成交，挂单
    exchange.SetContractType("this_week")
    exchange.SetDirection("buy")
    var ticker = exchange.GetTicker()
    Log(ticker)
    exchange.Buy(ticker.Last - 50, 1)

    // 下一个季度的卖单，价格加上50保证不会成交，挂单，并已经切换成了季度合约
    exchange.SetContractType("quarter")
    exchange.SetDirection("sell")
    ticker = exchange.GetTicker()
    Log(ticker)
    exchange.Sell(ticker.Last + 50, 1)

    // 获取未完成的订单
    Log("orders", exchange.GetOrders())
}
```

![](https://dn-filebox.qbox.me/98fb48a1fabf86c59e52c62de99a0ab18207f8bb.png)
获取的未完成的订单信息：
```
[{"Id":17116430886,"Amount":1,"Price":808.4,"DealAmount":0,"AvgPrice":0,"Status":0,"Type":1,"ContractType":"quarter"}]
```
由此可见，```exchange.GetOrders()```获取的订单仅仅是当前设置合约的未完成的订单。
      
#### exchange.SetPrecision(...)

```exchange.SetPrecision(PricePrecision, AmountPrecision)```，设置价格与品种下单量的小数位精度,设置后会自动截断，参数值：PricePrecision为number类型，用来控制价格后面的小数点位，AmountPrecision为number类型，用来控制数量后面的小数点位。PricePrecision和AmountPrecision都必须是整型number。

JavaScript范例：
```javascript
function main(){
    exchange.SetPrecision(2, 3);     // 设置价格小数位精度为2位,品种下单量小数位精度为3位
}    
```

注意：
- 回测不支持该函数，回测的数值精度会自动处理。

#### exchange.SetRate(Scale)

```exchange.SetRate(Scale)```，设置交易所的流通货币的汇率，参数值：Scale为number类型。返回值：为number类型。

JavaScript范例：
```javascript
function main(){
    exchange.SetRate();  // 如果不加参数，则恢复系统内置汇率
    exchange.SetRate(1); // 就是禁用汇率转换
}
```

注意：
* 如果没有调用```exchange.SetRate()```设置过转换汇率，```exchange.GetRate()```默认返回的汇率值是1，即当前显示的计价货币没有发生过汇率转换。
* 如果使用```exchange.SetRate()```设置过一个汇率值，例如7，那么当前```exchange```这个交易所对象代表的交易所的流通货币的行情、深度、下单价格等等所有价格信息，都会被乘以设置的汇率7，进行转换。
* 例如exchange是以美元为计价货币的交易所，```exchange.SetRate(7)```后，机器人所有价格都会被乘7转换成接近CNY的价格。此时使用```exchange.GetRate()```获取的汇率值就是7。

#### exchange.IO(...)

```exchange.IO("api", httpMethod, resource, params)```，调用交易所其它功能接口。参数值：httpMehod为string类型，填入请求类型"POST"或者"GET",resource为string类型,填入路径,params为string类型，填入交互参数。

使用此函数需要去交易所了解该交易所的API接口，用来扩展FMZ没有添加的功能(提交POST请求不必担心参数加密过程，FMZ在底层已经完成加密，只要填入相应参数即可)。
举个例子，比如FMZ平台目前不支持bitfinex交易所的保证金杠杆交易，我们可以通过IO函数来实现这一个功能,按照以下步骤。

* 先找到bitfinex的API接口说明页面：[bitfinex](https://bitfinex.readme.io/v1/docs/rest-auth)。
* 然后我们得知下单是以POST请求交互的，所以我们把参数httpMethod传入"POST"保证金交易的下单地址为：```https://api.bitfinex.com/v1/order/new```。因为FMZ已经在内部指定了根地址，所以我们只需要把参数resource的值传入```"/v1/order/new"```就行了。
* 然后还剩params参数没有填入，params变量代表了所要交互的信息，我们把各种信息以"&"符号链接起来发送即可，我们先到[bitfinex](https://bitfinex.readme.io/v1/docs/rest-auth)查看得知下一个买单或卖单需要5个参数，分别是：```symbol```，```amount```，```price```，```side```，```type```。我们分别给这5个参数赋值，假如我们要买莱特币LTC，数量为1个，价格为10，为保证金交易模式，那么我们可以构造这么一个字符串：```"symbol=ltc&amount=1&price=10&side=buy&type=limit"```。
* 最后我们把以上结合通过一行代码即可交易：

  JavaScript范例：
  ```javascript
  function main(){
      exchange.IO("api","POST","/v1/order/new","symbol=ltc&amount=1&price=10&side=buy&type=limit");
  }
  ```
  全部代码例子可到FMZ策略广场：[bitfinex保证金交易](https://www.fmz.com/strategy/57333)查看。

* 注意：
  如果params即Http请求参数，需要传入JSON形式的字符串，需要用单引号(符号 ' )写在参数值左右。
  例如：bitfinex交易所。

  JavaScript范例：
  ```javascript
  function main () {
      var message = "symbol=" + basecurrency + quotecurrency + "&amount='" + amount.toString() + "'&price=" + price.toString() + "&side=buy" + "&type=limit"
      var id = exchange.IO("api", "POST", "/v1/order/new", message)
  }
  ```

- OKEX 范例：

  JavaScript范例：
  ```javascript
  function main(){
      /*
          URL: /api/v1/future_position.do
          symbol        String 是  btc_usd   ltc_usd    eth_usd    etc_usd    bch_usd
          contract_type String 是  合约类型: this_week:当周   next_week:下周   quarter:季度
          api_key       String 是  用户申请的apiKey
          sign          String 是  请求参数的签名    
      */
      var ret = exchange.IO("api", "POST", "/api/v1/future_position.do", "symbol=eth_usd&contract_type=this_week")
      Log(ret)
  }
  ```
  
  返回数据：
  ```
  {
      "result": true,
      "holding": [{
          "buy_available": 0,
          "contract_id": 201876560020041,
          "sell_amount": 0,
          "sell_profit_real": 0.07166192,
          "buy_profit_real": -0.00003518,
          "contract_type": "this_week",
          "create_date": 1516881053000,
          "buy_price_avg": 1093.737,
          "lever_rate": 10,
          "sell_price_cost": 933.14087684,
          "buy_price_cost": 1093.737,
          "sell_price_avg": 933.14087684,
          "sell_available": 0,
          "symbol": "eth_usd",
          "buy_amount": 0
      }],
      "force_liqu_price": "0.000"
  }
  ```

IO 函数修改机器人的其它设置：

- 切换当前交易所的交易对
  
  ```exchange.IO("currency", "ETH_BTC")```
  
  这样就会通过代码切换机器人创建时配置的交易对。
  
  注意：
  * 1、如果在火币现货交易所对象切换了websocket协议模式，则不能使用```exchange.IO("currency", "XXX_YYY")```切换币种。
  * 2、```exchange.IO("currency", "ETH_BTC")```仅支持实盘，回测不支持。
  
- IO函数切换交易所API基地址（REST协议,部分交易所不支持）

  例如：火币交易所的API基地址，资料来源：火币API文档
  Pro站：国内服务器建议使用```api.huobipro.com```，其它服务器建议使用```api.huobi.pro```。

  切换基地址为：```api.huobi.pro```。

  JavaScript范例：
  ```javascript
  function main () {
      exchanges[0].IO("base", "http://api.huobi.pro")        // exchanges[0]就是机器人创建时，第一个添加的交易所对象
  }
  ```

  切换基地址为：```api.huobipro.com```。
  JavaScript范例：
  ```javascript
  function main () {
      exchanges[0].IO("base", "http://api.huobipro.com")
  }
  ```

- 切换为杠杠账户模式
  
  使用```exchange.IO("trade_margin")```切换为杠杠账户模式，下单、获取账户资产将访问交易所杠杆接口。
  使用```exchange.IO("trade_normal")```切换回普通账户模式。
  
  [支持的交易所列表](#交易所杠杆账户模式)

#### exchange.Log(...)

```exchange.Log(LogType, Price, Amount)```，不下单, 只记录交易信息。

注意：
* 此函数是```exchange```交易所对象的成员函数，区别于全局函数```Log()```。
* 参数值：**LogType**可为```LOG_TYPE_BUY```，```LOG_TYPE_SELL```，```LOG_TYPE_CANCEL```，price为价格，amount为数量，当**LogType**为```LOG_TYPE_CANCEL```的时候price为订单ID。

使用```exchange.Log(LogType, Price, Amount)```可以进行实盘跟单测试，模拟下单，可以辅助记录下单。

JavaScript范例：
```javascript
function main() {
    exchange.Log(LOG_TYPE_BUY, 999, 0.1)      // 下单类型买入，价格999，数量 0.1
    exchange.Log(LOG_TYPE_CANCEL, id)         // 取消订单
}
```

#### exchange.HMAC(...)

```exchange.HMAC(Algo, OutputAlgo, Data, Key)```，支持**md5**/**sha256**/**sha512**/**sha1**的**HMAC**加密计算，只支持实盘。
```exchange.HMAC("sha256", "hex", "xxxxx", "{{secretkey}}")```
引用```accessKey```，使用```"{{accesskey}}"```。
引用```secretKey```，使用```"{{secretkey}}"```，也可以使用明文```"abc-123-xxxx"```（举例）。
```"{{accessKey}}"、"{{secretkey}}"```方式仅在该函数使用时有效。
OutputAlgo支持："hex","base64"。
[具体例子](https://www.fmz.com/strategy/128624)

Bitmex仓位变化推送微信（wss协议,需要bitmex api ID）
JavaScript策略：
```javascript
function main() {
    var APIKEY = "your Access Key(Bitmex API ID)"
    var expires = parseInt(Date.now() / 1000) + 10
    var signature = exchange.HMAC("sha256", "hex", "GET/realtime" + expires, "{{secretkey}}")
    var client = Dial("wss://www.bitmex.com/realtime", 60)
    var auth = JSON.stringify({args: [APIKEY, expires, signature], op: "authKeyExpires"})
    var pos = 0
    client.write(auth)
    client.write('{"op": "subscribe", "args": "position"}')
    while (true) {
        bitmexData = client.read()
        if(bitmexData.table == 'position' && pos != parseInt(bitmexData.data[0].currentQty)){
            Log('position change', pos, parseInt(bitmexData.data[0].currentQty), '@')
            pos = parseInt(bitmexData.data[0].currentQty)
        }
    }
}
```

#### exchange.Go(...)

```exchange.Go(Method, Args…)```，多线程异步支持函数,可以把所有支持的函数的操作变成异步并发的.(只支持数字货币交易平台)。参数值：Method为string类型，函数名。

注意：
* 该函数只在实盘运行时创建多线程执行任务，回测不支持多线程并发执行任务（回测可用，但是还是顺序执行）。
* Go函数返回对象后，通过该对象调用其wait函数获取线程返回数据时，必须wait获取完成后，该线程才会自动释放。
* 简单表述就是，申请的线程 无论执行成功或者失败，必须由wait函数获取到结果，并由托管者自动释放通过Go函数申请的线程资源。
* 如果最终wait函数的返回结果没有被获取，线程资源不会自动释放，会导致申请的线程累积，超过2000个会报错："too many routine wait, max is 2000"。

支持的函数:```GetTicker```,```GetDepth```,```GetTrades```,```GetRecords```,```GetAccount```,```GetOrders```,```GetOrder```,```CancelOrder```,```Buy```,```Sell```,```GetPosition```

JavaScript范例：
```javascript
function main(){
    var a = exchange.Go("GetTicker"); // GetTicker 异步多线程执行 
    var b = exchange.Go("GetDepth"); 
    var c = exchange.Go("Buy", 1000, 0.1); 
    var d = exchange.Go("GetRecords", PERIOD_H1);
                                      // 上面四种操作是并发多线程异步执行, 不会耗时, 立即返回的
    var ticker = a.wait();            // 调用wait方法等待返回异步获取ticker结果 
    var depth = b.wait();             // 返回深度, 如果获取失败也是有可能返回null的 
    var orderId = c.wait(1000);       // 返回订单号, 限定1秒超时, 超时返回undefined, 此对像可以继续调用wait等待如果上次wait超时 
}
```

注意:
* 判断```undefiend```要用```typeof(xx) === "undefined"```, 因为```null == undefined```在JavaScript里是成立的。

```javascript
function main() {
    var d = exchange.Go("GetRecords", PERIOD_H1);
    var records = d.wait();   // 等待K线结果
    var ret = d.wait();       // 这里wait了一个已经wait过且结束的异步操作,会返回null,并记录出错信息
}
```

Python与JavaScript的区别,Python的```wait```返回两个参数,第一个是异步的api返回的结果,第二个表示是异步调用是否完成。

Python范例：
```python
def main():
    d = exchange.Go("GetRecords", PERIOD_D1)
    ret, ok = d.wait()          # ok是一定返回True的, 除非策略被停止
    ret, ok = d.wait(100)       # ok返回False, 如果等待超时, 或者wait了一个已经结束的实例
```

### 账户信息
#### exchange.GetAccount()
  
```exchange.GetAccount()```，将返回交易所账户信息。返回值:```Account```结构结构体。
  
- [```Account```结构体](#Account) 

JavaScript范例：
```javascript
function main(){
    var account = exchange.GetAccount();
    Log("账户信息，Balance:", account.Balance, "FrozenBalance:", account.FrozenBalance, "Stocks:",
        account.Stocks, "FrozenStocks:", account.FrozenStocks);
}
```
  
#### exchange.GetName()
  
```exchange.GetName()```，返回交易所名称。返回值:string类型。

命令行版本的托管者，可以使用```-v```命令打印交易所名称列表。
  
#### exchange.GetLabel()
  
```exchange.GetLabel()```，返回交易所自定义的标签。返回值:string类型。
  
#### exchange.GetCurrency()
  
```exchange.GetCurrency()```，返回交易所操作的货币对名称如LTC_BTC，传统期货CTP返回的固定为STOCK。返回值:string类型。
  
#### exchange.GetQuoteCurrency()
  
```exchange.GetQuoteCurrency()```。返回交易所操作的基础货币名称,例如BTC_CNY就返回CNY,ETH_BTC就返回BTC。返回值:string类型。

### 期货交易
期货支持传统商品期货CTP协议，易盛接口。支持数字货币期货交易所例如：OKEX，BitMEX等。
- 对于商品期货合约代码不太熟悉可以查询：[商品期货量化用表 -- 合约代码](https://www.fmz.com/bbs-topic/1485)

#### exchange.GetPosition()

```exchange.GetPosition()```，获取当前持仓信息，可以传入一个参数，指定要获取的合约类型。返回值：```position```结构体数组。

- [```Position```结构体](#Position)

JavaScript范例：
```javascript
// 注意：GetPosition函数获取的是所有持仓品种的持仓信息,如果没有持仓返回空数组，所以引用前要先判断
// 交易所设置为OKEX期货时，如果合约设置为交割合约，获取的是当周、次周、季度持仓数据，数据类型为position数据类型的数组
// 交易所设置为OKEX期货时，如果合约设置为永续合约，获取的是包含永续合约持仓数据的position数据类型的数组
function main(){
    exchange.SetContractType("this_week");
    exchange.SetMarginLevel(10);
    exchange.SetDirection("buy");
    exchange.Buy(10000, 2);
    position = exchange.GetPosition();
    if(position.length>0){
        Log("Amount:", position[0].Amount, "FrozenAmount:", position[0].FrozenAmount, "Price:",
            position[0].Price, "Profit:", position[0].Profit, "Type:", position[0].Type,
            "ContractType:", position[0].ContractType);
    }
}
```

#### exchange.SetMarginLevel(...)

```exchange.SetMarginLevel(MarginLevel)```，设置杆杠大小。参数值：number整型。
设置数字货币期货下单的杆杠大小，例如：

JavaScript范例：
```javascript
function main() {
    exchange.SetMarginLevel(10)
}
```

注意：
- 只支持数字货币期货。
- 回测支持切换杠杆。
      
#### exchange.SetDirection(...)

```exchange.SetDirection(Direction)```，设置Buy或者Sell下单类型。参数值：string类型。
SetDirection函数设置期货交易方向和下单函数之间的对应关系。

|下单函数|SetDirection函数的参数设置的方向|备注|
|-|-|-|
|exchange.Buy|"buy"|买入开多仓|
|exchange.Buy|"closesell"|买入平空仓|
|exchange.Sell|"sell"|卖出开空仓|
|exchange.Sell|"closebuy"|卖出平多仓|

**Direction**可以取**buy**，**closebuy**，**sell**，**closesell**四个参数，传统期货多出**closebuy_today**，与**closesell_today**，指平今仓，默认为**closebuy**/**closesell**为平昨仓。对于CTP传统期货，可以设置第二个参数”1”或者”2”或者”3”，分别指”投机”，“套利”，“套保”，不设置默认为投机。

JavaScript范例：
```javascript
function main(){
    exchange.SetContractType("this_week")    // 举例设置为OKEX期货当周合约
    exchange.SetMarginLevel(5);              // 设置杠杆为5倍
    exchange.SetDirection("buy");            // 设置下单类型为做多
    exchange.Buy(1000, 2);                   // 以1000的价格，合约数量为2张下单
    exchange.SetMarginLevel(5);
    exchange.SetDirection("closebuy"); 
    exchange.Sell(1000, 2);
}
```

#### exchange.SetContractType(...)

```exchange.SetContractType(ContractType)```，设置合约类型。参数值：string类型。
传统的CTP期货的**ContractType**就是指的合约ID，如```SetContractType("au1506")```。返回合约的详细信息,如最少一次买多少,手续费,交割时间等，主力连续合约为代码为**888**，如**MA888**，连续指数合约为**000**如**MA000**，**888**与**000**为虚拟合约交易只支持回测,实盘只支持获取行情。

订阅虚拟合约成功以后,返回的字段里面的```InstrumentID```是主力合约(会在订阅同时获取),方便策略实盘下单做映射用。

数字货币合约，例如：
OKEX交割期货有```this_week```,```next_week```,```quarter```三个参数，永续合约为：```swap```。

JavaScript范例：
```javascript
function main() {
    exchange.SetContractType("this_week");    // 设置为当周合约
}
```

详细介绍支持的数字货币合约交易所每个交易所的合约命名：
- OKEX 
  设置为永续合约：```exchange.SetContractType("swap")```
  设置为当周合约：```exchange.SetContractType("this_week")```
  设置为次周合约：```exchange.SetContractType("next_week")```
  设置为季度合约：```exchange.SetContractType("quarter")```

- HuobiDM
  设置为当周合约：```exchange.SetContractType("this_week")```
  设置为次周合约：```exchange.SetContractType("next_week")```
  设置为季度合约：```exchange.SetContractType("quarter")```
  
- BitMEX 
  设置为永续合约：```exchange.SetContractType("XBTUSD")```
  具体某个时间结算的合约，详情登录BitMEX查询各个合约代码，例如：```exchange.SetContractType("XBTM19")```
  
- GateIO 
  设置为永续合约，GateIO目前只有永续合约，不设置默认为```swap```，即永续合约：```exchange.SetContractType("swap")```
  
- Deribit
  设置为永续合约：```exchange.SetContractType("BTC-PERPETUAL")```
  具体某个时间结算的合约，详情参看Deribit官网，例如：```exchange.SetContractType("BTC-27APR18")```

- Binance 
  币安期货默认为永续合约，即合约代码：```swap```（目前只有永续合约）。
  合约只能设置为```swap```。

- Bibox
  Bibox永续合约的合约代码以LTC永续合约举例：```4LTC_USDT```。
  BTC永续合约为：```4BTC_USDT```。

- Coinbene
  默认为永续合约，合约代码：```swap```。

- BFX
  默认为当前币种的永续合约，以LTC的永续合约举例：```ltc```。
  BTC永续合约为：```btc```

- Bit-Z
  默认为当前交易对的永续合约，合约代码：```swap```。
  Bit-Z比较特殊，合约分为「币作为保证金」的合约，「USDT作为保证金」的合约，「交易所平台币作为保证金」的合约，使用时需要注意，详情参看：[链接](https://www.fmz.com/bbs-topic/4466)

- FMex
  默认为当前交易对的永续合约，合约代码：```swap```。
  相关汇总帖子：[链接](https://www.fmz.com/bbs-topic/4476)
  
在编写数字货币策略时，调用```exchange.SetContractType(ContractType)```函数返回数字货币合约参数**ContractType**设置的合约的详细信息。
例如，运行设置交易所对象为OKEX合约的策略：

JavaScript范例：
```javascript
function main(){
    var ret = exchange.SetContractType("this_week")     // 设置合约为当周
    Log(ret)                                            // 返回当周合约的信息
}
```

返回数据：```{"instrument":"LTC-USD-190906"}```
      
#### IO函数（商品期货扩展）

传统商品期货扩展的IO功能

- ```exchange.IO("status");``` 
  
  返回true证明与CTP服务器行情与数据的两台服务器都连接正常。
  
  JavaScript范例：
  ```javsscript
  funcation main() {
      while (!exchange.IO("status")) {
          LogStatus("正在等待与交易服务器连接, " + new Date());
      }
  }
  ```
  
- ```exchange.IO("wait", Timeout);```
  当前交易所有任何品种更新行情信息或订单成交时才返回,可带第二个参数(毫秒数)指定超时,超时返回null,正常返回```EventTick```/```OrderEvent```结构, 结合```exchange.IO("mode", 0)```函数使用,这样配合使用就可以使程序在有最新行情时进行响应，执行程序逻辑。
  如果```Timeout```参数设置```-1```该函数设置为立即返回。
  
  EventTick: ```{Event:"tick", Index:交易所索引, Nano:事件纳秒级时间, Symbol:合约名称}```
  OrderTick: ```{Event:"order", Index:交易所索引, Nano:事件纳秒级时间, Order:订单信息}```
  只支持商品期货实盘。
   
  举个简单的实现回调机制的例子:

  Python范例：
  ```python
  def on_tick(symbol):
      Log("symbol update")
      exchange.SetContractType(symbol)
      Log(exchange.GetTicker())

  def on_order(order):
      Log("order update", order)

  def main():
      # wait connect trade server
      while not exchange.IO("status"):
          Sleep(10)
      # switch push mode
      exchange.IO("mode", 0)
      # subscribe instrument
      _C(exchange.SetContractType, "MA001")
      while True:
          e = exchange.IO("wait")
          if e:
              if e.event == "tick":
                  on_tick(e.Symbol)
              elif e.event == "order":
                  on_order(e.Order)
  ```
   
- ```exchange.IO("wait_any");```
  
  同上,但是指的是有任何一个交易所收到行情信息时就返回,```EventTick```里的```Index```指交易所索引。
  用于多交易所对象（多个期货公司前置服务器）收集行情数据时。
  只支持商品期货实盘。
  
- ```exchange.IO("instruments");```
  
  返回交易所所有的合约列表```{合约名:详情}```字典形式,只支持实盘。
  
  JavaScript范例：
  ```javascript
  function main() {
      while (!exchange.IO("status")) {
          LogStatus("正在等待与交易服务器连接, " + new Date());
      }

      Log("开始获取所有合约");
      var instruments = _C(exchange.IO, "instruments");
      Log("合约列表获取成功");
      var len = 0;
      for (var instrumentId in instruments) {
          len++;
      }
      Log("合约列表长度为:",len);
  }
  ```
  
- ```exchange.IO("products");```
  
  返回交易所所有的产品列表```{产品名:详情}```字典形式,只支持实盘。
  
- ```exchange.IO("subscribed");```
  
  返回已订阅行情的合约,格式同上,只支持实盘。

- ```exchange.IO("settlement");```
  
  结算单查询,不加第二个参数默认返回之前一个交易日的,加参数如”20170317”指返回20170317的结算单,只支持实盘。
      
#### StrDecode()

商品期货CTP协议中的汉字是GBK编码可用此函数解码。

详细例子参看以下：**IO函数调用CTP接口**章节中「复杂的例子」。
      
#### IO函数调用CTP接口

发明者量化的CTP(商品期货)终端提供了完整的全API实现,当发明者平台的API满足不了你需要的功能时。可以用```exchange.IO```函数进行更深层的系统调用,完全兼容官方的Api名称,以几个简单的例子做为介绍。

- 查询投资者信息

  JavaScript范例：
  ```javascript
  function main() {
      while (!exchange.IO("status")) {
          LogStatus("正在等待与交易服务器连接, " + new Date());
      }

      Log(exchange.IO("api", "ReqQryInvestor"))
  }
  ```

- 修改密码
  
  JavaScript范例：
  ```javascript
  function main() {
      exchange.IO("api", "ReqUserPasswordUpdate", {BrokerID: "9999", UserID: "11111", OldPassword: "oldpass", NewPassword: "newpass"})
  }
  ```

- 复杂的例子
  
  JavaScript范例：
  ```javascript
  function main() {
      // 如果再加一个参数值为false表示不等待返回值,只发送请求
      // 第三个参数只需要填充需要的字段,也可省略此参数,如果类型为char,传长度为1的字符串即可
      var r = exchange.IO("api", "ReqQryProduct", {ProductID: "MA"}); 
      if (!r) {                                                        // CTP未登陆的时候会失败
          return
      }
      _.each(r, function(item) {                                       // IO请求可能返回多个数据包,所以以数组的形式返回
          _.each(item, function(f) {                                   // 便历数据包的所有数据类型,一个数据包可能包含多个具体数据
                                                                       // 具体数据类型的名称,请参看CTP官方文档http://www.sfit.com.cn/5_2_DocumentDown.htm
              if (f.Name == 'CThostFtdcProductField') {                // 取出来需要的数据,Name为此数据的类型,Value为此数据的值
                  f.Value.ProductName = StrDecode(f.Value.ProductName) // CTP中的汉字是GBK编码可用此函数解码
                  Log(f.Value)                                         // 打印查询的的甲醇的信息
              }
          })
      });
  }
  ```

- 查询结算单
  
  JavaScript范例：
  ```javascript
  function main() {
      while (!exchange.IO("status")) {
          LogStatus("正在等待与交易服务器连接, " + new Date());
      }

      var r = exchange.IO("api", "ReqQrySettlementInfo", {TradingDay: "20190506"});    // 也可不指定日期
      var s = ''
      _.each(r, function(item) {
          _.each(item, function(f) {
              if (f.Name == 'CThostFtdcSettlementInfoField') {
                  s += f.Value.Content
              }
          })
      });
      Log(StrDecode(s));
  }
  ```
  
- CTP 相关资料帖：
  
  [资料地址](https://www.fmz.com/bbs-topic/3756)
      
#### 传统商品期货

传统商品期货API获取更多信息

JavaScript范例：
```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date());
    }
    
    exchange.GetAccount();
    Log(exchange.GetRawJSON());                        // 在GetAccount成功后调用,获取更详细的账户信息,可以用JSON.parse解析
}
```

也支持```exchange.GetTicker()```，```exchange.GetDepth()```调用后，调用```exchange.GetRawJSON()```，以及```exchange.GetPosition()```与```exchange.GetOrders()```，```exchange.GetOrder(Id)```这三个调用后的详细反馈数据。

- 期货交易中```exchange.Buy(Price, Amount)```,```exchange.Sell(Price, Amount)```,```exchange.CancelOrder(Id)```和现货交易的区别。

  ```exchange.Buy(Price, Amount)```或```exchange.Sell(Price, Amount)```之前需要调用```exchange.SetDirection(Direction)```明确操作类型，如: 

  JavaScript范例：
  ```javascript
  function main() {
      while (!exchange.IO("status")) {
          LogStatus("正在等待与交易服务器连接, " + new Date());
      }

      exchange.SetDirection("sell");               // 设置为开空头仓位，调用exchange.Sell(...) 函数下单开空头仓位
      exchange.Sell(1000, 2);
      exchange.CancelOrder(123);
  }
  ```

- 商品期货支持自定义订单类型（支持实盘，回测暂不支持）。

  以后缀方式指定,附加在`_`后面比如：

  CTP协议：
  
  ```exchange.SetDirection("buy_ioc");```
  交易所暂不支持这种类型：```exchange.SetDirection("sell_gtd-20170111");```
  
  CTP协议：

  |后缀|意义|对应CTP原始值|
  |-|-|-|
  |ioc|立即完成，否则撤销|THOST_FTDC_TC_IOC|
  |gfs|本节有效|THOST_FTDC_TC_GFS|
  |gfd|当日有效|THOST_FTDC_TC_GFD|
  |gtd|指定日期前有效|THOST_FTDC_TC_GTD|
  |gtc|撤销前有效|THOST_FTDC_TC_GTC|
  |gfa|集合竞价有效|THOST_FTDC_TC_GFA|
  |fak|部分成交，撤销剩余部分|THOST_FTDC_TC_IOC|
  |fok|未能完全成交，全部撤销|THOST_FTDC_TC_IOC|

  易盛协议：
  
  |后缀|意义|对应易盛协议原始值|
  |-|-|-|
  |gfd|当日有效|TAPI_ORDER_TIMEINFORCE_GFD|
  |gtc|撤销前有效|TAPI_ORDER_TIMEINFORCE_GTC|
  |gtd|指定日期前有效|TAPI_ORDER_TIMEINFORCE_GTD|
  |fak|部分成交，撤销剩余部分|TAPI_ORDER_TIMEINFORCE_FAK|
  |ioc|立即完成，否则撤销|TAPI_ORDER_TIMEINFORCE_FAK|
  |fok|未能完全成交，全部撤销|TAPI_ORDER_TIMEINFORCE_FOK|

- 易盛协议

  - 执行```exchange.GetOrder(id)```、```exchange.GetOrders()```、```exchange.GetPosition()```、```exchange.GetAccount()```接口时立即返回
    这些接口在交易所对象配置为易盛协议时，是立即返回的，本地维护数据，由期货公司前置机推送数据更新，不会阻塞。

### 日志信息
#### Log(...)

```Log(message)```，保存一条信息到日志列表。参数值：message可以是任意类型。
如果在字符串后面加上@字符则消息会进入推送队列,推送到使用绑定的微信账号上(账户安全里绑定)(50条/小时, 1条/5秒 限制)
注意：
- 微信推送的信息不能重复！（否则只会推送1条。）
- 「调试工具」不支持微信推送。

JavaScript范例：
```javascript
function main() {
    Log("微信你好 !@");
    Log("微信你好, #ff0000@");      // 字符串内加入#ff0000，打印日志显示为红色，注意：回测系统不支持微信推送！
}
```

Log支持打印base64编码后的图片,以"`"开头,以"`"结尾,如:
JavaScript范例：
```javascript
function main() {
    Log("`data:image/png;base64,AAAA`")
}
```

Log支持直接打印Python的```matplotlib.pyplot```对象,只要对象包含savefig方法就可以直接Log打印,如:
Python范例：
```python
import matplotlib.pyplot as plt 
def main(): 
    plt.plot([3,6,2,4,7,1]) 
    Log(plt)
```

#### LogProfit(Profit)

```LogProfit(Profit)```，记录盈利值，这个为总盈利的值，打印收益数值，并根据收益数值绘制收益曲线，参数值：**Profit**为**number**类型。

可以以字符```&```结尾，实现只绘制收益图表，不打印收益日志：```LogProfit(10, '&')```。
      
#### LogProfitReset()
  
```LogProfitReset()```，清空所有收益日志,可以带一个数字参数,指定保留的条数。
      
#### LogStatus(...)

```LogStatus(Msg)```，此信息不保存到日志列表里,只更新当前机器人的状态信息,在日志上方显示,可多次调用,更新状态。参数值：Msg可以为任意类型。

JavaScript范例：
```javascript
function main() {
    LogStatus('这是一个普通的状态提示');
    LogStatus('这是一个红色字体的状态提示#ff0000');
    LogStatus('这是一个多行的状态信息\n我是第二行');
}
```

```LogStatus()```支持打印base64编码后的图片,以``` ` ```开头,以``` ` ```结尾,如:```LogStatus("`data:image/png;base64,AAAA`")```。
```LogStatus()```支持直接传入Python的```matplotlib.pyplot```对象,只要对象包含savefig方法就可以传入```LogStatus()```函数，如:

Python范例：
```python
import matplotlib.pyplot as plt 
def main():
    plt.plot([3,6,2,4,7,1])
    LogStatus(plt) 
```

JavaScript范例：
```javascript
function main() {
    var table = {type: 'table', title: '持仓信息', cols: ['列1', '列2'], rows: [ ['abc', 'def'], ['ABC', 'support color #ff0000']]}; 
    LogStatus('`' + JSON.stringify(table) + '`');                       // JSON序列化后两边加上`字符,视为一个复杂消息格式(当前支持表格)
    LogStatus('第一行消息\n`' + JSON.stringify(table) + '`\n第三行消息');  // 表格信息也可以在多行中出现
    LogStatus('`' + JSON.stringify([table, table]) + '`');              // 支持多个表格同时显示,将以TAB显示到一组里
                                                                        // 也可以构造一个按钮在表格中,策略用GetCommand接收cmd属性的内容
    var table = { 
        type: 'table', 
        title: '持仓操作', 
        cols: ['列1', '列2', 'Action'], 
        rows: [ 
            ['abc', 'def', {'type':'button', 'cmd': 'coverAll', 'name': '平仓'}]
        ]
    }; 
    LogStatus('`' + JSON.stringify(table) + '`') 
    // 或者构造一单独的按钮
    LogStatus('`' + JSON.stringify({'type':'button', 'cmd': 'coverAll', 'name': '平仓'}) + '`') 
    // 可以自定义按钮风格(bootstrap的按钮属性)
    LogStatus('`' + JSON.stringify({'type':'button', 'class': 'btn btn-xs btn-danger', 'cmd': 'coverAll', 'name': '平仓'}) + '`')
}
```

合并```LogStatus()```函数画出的表格内的单元格：

- 横向合并
  
  JavaScript范例：
  ```javascript
  function main() {
      var table = { 
          type: 'table', 
          title: '持仓操作', 
          cols: ['列1', '列2', 'Action'], 
          rows: [ 
              ['abc', 'def', {'type':'button', 'cmd': 'coverAll', 'name': '平仓'}]
          ]
      } 
      var ticker = exchange.GetTicker()
      table.rows.push([{body : JSON.stringify(ticker), colspan : 2}, "abc"])    // 添加一行数据，第一个和第二个单元格合并，并且输出ticker变量在合并后的单元格内
      LogStatus('`' + JSON.stringify(table) + '`')
  }
  ```
  
- 纵向合并

  JavaScript范例：
  ```javascript
  function main() {
      var table = { 
          type: 'table', 
          title: '持仓操作', 
          cols: ['列1', '列2', 'Action'], 
          rows: [ 
              ['abc', 'def', {'type':'button', 'cmd': 'coverAll', 'name': '平仓'}]
          ]
      } 

      var ticker = exchange.GetTicker()
      var depth = exchange.GetDepth()

      table.rows.push([{body : JSON.stringify(ticker), colspan : 2}, "abc"])
      table.rows.push([{body : JSON.stringify(depth), rowspan : 3}, "第二格", "abc"])
      table.rows.push(["B1", "C1"])                                            // A1被上一行第一个单元格合并
      table.rows.push(["B2", "C2"])                                            // A2被上一行第一个单元格合并
      table.rows.push(["A3", "B3", "C3"])
      LogStatus('`' + JSON.stringify(table) + '`')
  }
  ```
  
  ![](https://www.fmz.com/upload/asset/61d665d831870a46c58968bebc169e74.png)

C++范例：
``` cpp
#include <sstream>
void main() {
    string name = "Jack";
    int age = 18;

    stringstream ss;
    string str_age;
    ss<<age;
    ss>>str_age;
    json tbl = R"({"type" : "table", "title" : "AAA", "cols" : ["Name", "Age"], "rows": []})"_json; // 使用库nlohmann/json
    tbl["rows"].push_back({name + "#FF0000", str_age + "#FF0000"});
    tbl["rows"].push_back({"Lucy", "23"});
    LogStatus("`"+tbl.dump()+"`");                                                                  // 更新显示状态栏
}
```
![](https://dn-filebox.qbox.me/f3fd130f34ecf3bb497c6da746d6014d29487075.png)

除了可以分页显示表格，也可以多个表格自上而下排列。

JavaScript范例：
```javascript
function main(){
    var tab1 = {
        type : "table",
        title : "表格1",
        cols : ["1", "2"],
        rows : []
    }
    var tab2 = {
        type : "table",
        title : "表格2",
        cols : ["1", "2", "3"],
        rows : []
    }
    var tab3 = {
        type : "table",
        title : "表格3",
        cols : ["A", "B", "C"],
        rows : []
    }

    tab1.rows.push(["jack", "lucy"])
    tab2.rows.push(["apple", "pen", "apple pen"])
    tab3.rows.push(["pineapple", "pen", "pen-pineapple-apple-pen"])

    LogStatus('`' + JSON.stringify(tab1) + '`\n' + 
        '`' + JSON.stringify(tab2) + '`\n' +
        '`' + JSON.stringify(tab3) + '`')
  
    Log("exit")
}
```
运行效果：
![](https://dn-filebox.qbox.me/23836e6ee0ce87f826538e4f19af3f5da08be00c.png)

注意：
策略机器人运行时，在机器人页面，如果翻看历史记录时，状态栏会进入休眠状态，停止更新。
只有日志在第一页的时候，状态栏数据才会刷新。
      
#### EnableLog()
  
```EnableLog(IsEnable)```，打开或者关闭订单和出错信息的日志记录。参数值：**isEnable**为**bool**类型。

#### Chart(...)
自定义图表，画图函数。

```Chart({…})```，参数为可以JSON序列化的**HighStocks**的**Highcharts.StockChart**参数，比原生的参数增加一个```__isStock```属性，如果指定```__isStock:false```，则显示为普通图表。

注意：
如果设置```__isStock```属性为```false```，即使用的图表为:**Highcharts**。
如果设置```__isStock```属性为```true```，使用的图表为:**Highstocks**（默认__isStock为true）。

返回对像可以调用```add([series索引(如0), 数据])```向指定索引的series添加数据,调用```reset()```清空图表数据,reset可以带一个数字参数,指定保留的条数。

可以调用add([series索引(如0),数据,此数据在series中的索引])来更改数据。

可以为负数,-1指最后一个,-2是倒数第二个,如：
```chart.add([0, 13.5, -1])```，更改series[0].data的倒数第一个点的数据。

支持显示多个图表,配置时只需传入数组参数即可如:```var chart = Chart([{…}, {…}, {…}])```,比如图表一有两个series,图表二有一个series,图表三有一个series,那么add时指定0与1序列ID代表更新图表1的两个序列的数据,add时指定序列ID为2指图表2的第一个series的数据, 指定序列3指的是图表3的第一个series的数据。 

HighStocks: [http://api.highcharts.com/highstock](http://api.highcharts.com/highstock)

多图表显示相关的一些属性设置：[范例](https://www.fmz.com/strategy/38203)
  
例如图表配置对象：

JavaScript范例：
```javascript
var cfgA = {
    extension: {
        layout: 'single', // 不参于分组，单独显示，默认为分组 'group'
        height: 300,      // 指定高度
        col: 8            // 指定宽度占的单元值，总值为12
    },
    title: {
        text: '盘口图表'
    },
    xAxis: {
        type: 'datetime'
    },
    series: [{
        name: '买一',
        data: []
    }, {
        name: '卖一',
        data: []
    }]
}

var cfgB = {
    title: {
        text: '差价图'
    },
    xAxis: {
        type: 'datetime'
    },
    series: [{
        name: '差价',
        type: 'column',
        data: []
    }]
}

var cfgC = {
    __isStock: false,
    title: {
        text: '饼图'
    },
    series: [{
        type: 'pie',
        name: 'one',
        data: [                    // 指定初始数据后不需要用add函数更新,直接更改图表配置就可以更新序列
            ["A", 25],
            ["B", 25],
            ["C", 25],
            ["D", 25]
        ]                
    }]
}

var cfgD = {
    extension: {
        layout: 'single',
        col: 8,                    // 指定宽度占的单元值,总值为12
        height: '300px'
    },
    title: {
        text: '盘口图表'
    },
    xAxis: {
        type: 'datetime'
    },
    series: [{
        name: '买一',
        data: []
    }, {
        name: '卖一',
        data: []
    }]
}

var cfgE = {
    __isStock: false,
    extension: {
        layout: 'single',
        col: 4,
        height: '300px'
    },
    title: {
        text: '饼图2'
    },
    series: [{
        type: 'pie',
        name: 'one',
        data: [
            ["A", 25],
            ["B", 25],
            ["C", 25],
            ["D", 25]
        ]
    }]
};
```

- ```cfgA.extension.layout```属性

  如果设置此属性，值为 "single"，则图表不会叠加（不会以分页标签方式显示），会单独显示（平铺显示）。
      
- ```cfgA.extension.height```属性

  此属性用于设置图表的高度，值可以为数值类型，或以"300px"方式设置。

- ```cfgA.extension.col```属性
  
  此属性用于设置图表的宽度，页面宽度一共划分为12个单元，设置8即该图表占用8个单元宽度。
  
  以上范例中图表配置对象，显示效果：
  
  ![](https://www.fmz.com/upload/asset/166eb1fbc8087dde5c01.png)
  ![](https://www.fmz.com/upload/asset/16dd44fc37710d7686dd.png)
  
- 图表配置对象上的数据直接修改图表配置，然后更新图表即可实现数据更新：

  例如范例中：
  JavaScript范例部分代码：
  ```javascript
  cfgC.series[0].data[0][1] = Math.random() * 100;
  cfgE.series[0].data[0][1] = Math.random() * 100;
  // update实际上等于重置了图表的配置。
  chart.update([cfgA, cfgB, cfgC, cfgD, cfgE]);
  ```
  
  通过add方法更新数据，例如给饼图增加一个项目。
  JavaScript范例部分代码：
  ```javascript
  // 为饼图清加一个数点，add只能更新通过add方式添加的数据点，内置的数据点无法后期更新。
  chart.add(3, {
      name: "ZZ",
      y: Math.random() * 100
  });
  ```

- **附带一个使用Chart函数的例子**

  JavaScript范例1：
  ```javascript
  var chart = {                                           // 这个chart在JavaScript语言中是对象，在使用Chart函数之前我们需要声明一个配置图表的对象变量chart
      __isStock: true,                                    // 标记是否为一般图表，有兴趣的可以改成false运行看看
      tooltip: {xDateFormat: '%Y-%m-%d %H:%M:%S, %A'},    // 缩放工具
      title : { text : '差价分析图'},                       // 标题
      rangeSelector: {                                    // 选择范围
          buttons:  [{type: 'hour',count: 1, text: '1h'}, {type: 'hour',count: 3, text: '3h'}, {type: 'hour', count: 8, text: '8h'}, {type: 'all',text: 'All'}],
          selected: 0,
          inputEnabled: false
      },
      xAxis: { type: 'datetime'},                         // 坐标轴横轴即：x轴，当前设置的类型是：时间
      yAxis : {                                           // 坐标轴纵轴即：y轴，默认数值随数据大小调整
          title: {text: '差价'},                           // 标题
          opposite: false                                 // 是否启用右边纵轴
      },
      series : [                                          // 数据系列，该属性保存的是各个数据系列（线，K线图，标签等..）
          {name : "line1", id : "线1,buy1Price", data : []},                          // 索引为0，data数组内存放的是该索引系列的数据
          {name : "line2", id : "线2,lastPrice", dashStyle : 'shortdash', data : []}  // 索引为1，设置了dashStyle:'shortdash'即：设置虚线
      ]
  };
  function main(){
      var ObjChart = Chart(chart);              // 调用Chart函数，初始化图表
      ObjChart.reset();                         // 清空
      while(true){
          var nowTime = new Date().getTime();   // 获取本次轮询的时间戳，即一个毫秒的时间戳。用来确定写入到图表的X轴的位置
          var ticker = _C(exchange.GetTicker);  // 获取行情数据
          var buy1Price = ticker.Buy;           // 从行情数据的返回值取得买一价
          var lastPrice = ticker.Last + 1;      // 取得最后成交价，为了2条线不重合在一起，我们加1
          ObjChart.add([0, [nowTime, buy1Price]]); // 用时间戳作为X值，买一价作为Y值传入索引0的数据序列
          ObjChart.add([1, [nowTime, lastPrice]]); // 同上
          Sleep(2000);
      }
  }
  ```

  JavaScript范例2：
  ```javascript
  var chart = {                                   // 用于初始化图表的对象
      title: {text: "line数值触发 plotLines 值"},   // 图表标题
      yAxis: {                                    // Y轴相关设置
          plotLines: [{                           // 垂直于Y轴的水平线，用作触发线，是一个结构数组，可以设置多条触发线
              value: 0,                           // 触发线的值，设置多少这条线就在相应的数值位置显示
              color: 'red',                       // 设置触发线的颜色
              width: 2,                           // 宽度
              label: {                            // 显示的标签
                  text: '触发值',                  // 标签文本
                  align: 'center'                 // 标签位置居中
              }
          }]
      },
      xAxis: {type: "datetime"},                  // X轴相关设置，这里设置类型是时间轴
      series: [{name: "sin", type: "spline", data: []},
               {name: "cos", type: "spline", data: []}]  // 这个是比较重要的数据系列，可以设置多个数据系列，根据数组索引控制
  };
  function main(){
      var pi = 3.1415926535897;             // 圆周率
      var time = 0;                         // 用于记录时间戳的变量
      var angle = 0;                        // 角度
      var y = 0;                            // 坐标y值，用于接收正弦值、余弦值
      var objChart = Chart(chart);          // 调用API接口用chart对象初始化图表
      objChart.reset();                     // 初始清空图表
      chart.yAxis.plotLines[0].value = 1;   // 设置触发线的值为1
      while(true){                          // 循环
          time = new Date().getTime();      // 获取当前时刻的时间戳
          y = Math.sin(angle * 2 * pi / 360);   // 每500ms角度angle增加5度，计算正弦值
          objChart.add(0, [time, y]);           // 把计算出来的y值写入图表相应索引的数据系列add函数第一个参数为指定的索引
          y = Math.cos(angle * 2 * pi / 360);   // 计算余弦值
          objChart.add(1, [time, y]);
          angle += 5;                           // 增加5度
          Sleep(5000);                          // 暂停5秒，以免画图太频繁，数据增长过快
      }
  }
  ```

  C++版本```Chart```函数范例：
  图表配置：```Chart(R"EOF(string_Tab)EOF");```。
  
  string_Tab字符串：
  ``` cpp
  // string_Tab展开
  {
      "chart":{
          "type":"line"
      },
      "title":{
          "text":"简单图表"
      },
      "xAxis":{
          "title":{
              "text":"Date"
          }
      },
      "yAxis":{
          "title":{
              "text":"Number"
          }
      },
      "series":[
          {
              "name":"number",
              "data":[]
          }
      ]
  }
  ```
  
  C++范例：
  ``` cpp
  void main () {
      Chart c = Chart(R"EOF({"chart":{"type":"line"},"title":{"text":"简单图表"},"xAxis":{"title":{"text":"Date"}},"yAxis":{"title":{"text":"Number"}},"series":[{"name":"number","data":[]}]})EOF");
      c.reset();
      for (size_t i = 0; i < 10; i++) {
          // sprintf比如int64在32位与64位下有不同的参数, 所以最好跟平台有关的类型用toString变成字符串再传进去
          c.add(0, format("[%s, %d]", toString(Unix() + i).c_str(), rand() % 100));
      }
  }
  ```

  ![](https://dn-filebox.qbox.me/e7ca98598e3c82a40b949a3a2de40145a772699b.png)
      
#### LogReset()

```LogReset()```，清除日志，可以传入一个参数，指定保留最近日志条数，清除其余日志。每次启动的启动日志算一条，所以如果不传入参数，并且策略起始时没有日志输出，就会完全不显示日志，等待托管者日志回传（并非异常情况）。无返回值。

JavaScript范例：
```javascript
function main() {
    LogReset(10)     // 保留最近10条日志，清除其余日志。
}
```

#### LogVacuum()

```LogVacuum()```，回收**SQLite**删除数据时，占用的空间。

原因如下：
![](https://dn-filebox.qbox.me/efed3f62349b9f7682ed46aa9bbde40ba9380278.jpg)

### 全局函数
#### Version()
  
```Version()```，返回系统当前版本号，字符串值，如3.0。返回值：string类型。

#### Sleep(Millisecond)
  
```Sleep(Millisecond)```，休眠函数，使程序暂停一段时间。参数值：**Millisecond**为**number**类型。
参数为毫秒数,例如：```Sleep(1000)```为休眠一秒。

注意：
在使用```Python```语言编写策略时，对于轮询间隔等时间等待的操作应当使用```Sleep(Millisecond)```函数，不建议使用Python的time库的```time.time(second)```函数。
因为策略中使用```time.time(second)```函数后，在回测时，会让策略程序实际等待一定秒数（```second```参数设置暂停的秒数），导致策略回测非常慢。

#### IsVirtual()
  
```IsVirtual()```，判断是否是模拟回测。返回值：**bool**类型。
模拟回测状态返回**true**，实盘返回**false**。

#### Mail(...)

```Mail(smtpServer, smtpUsername, smtpPassword, mailTo, title, body)```，发送邮件函数。
参数值：都为**string**类型。返回值：**bool**类型，发送成功返回**true**。

smtpServer为发送邮箱smtp，smtpUsername为邮箱账号，smtpPassword为邮箱密码，mailTo为接受邮箱账号，title为标题，body为内容。例如:

JavaScript范例：
```javascript
function main(){
    Mail("smtp.163.com", "asdf@163.com", "password", "111@163.com", "title", "body")
}
```

注意：
阿里云服务器可能会封一些端口，导致邮件无法发出。如需更改端口，可以直接在第一个参数中加入端口号：
如：**qq的smtp.qq.com:587**，该端口测试可用。

如果出现报错：**unencryped connection**，需要修改```Mail```函数```smtpServer```参数为：
格式```ssl://xxxxx.com:xxx```举例QQ邮箱的SMTP的ssl方式：```ssl://smtp.qq.com:465```或者：格式```smtp://xxxxx.com:xxx```。

![](https://dn-filebox.qbox.me/1a44fac8bae38426abf33031be8781012e6c79cc.png)
      
#### SetErrorFilter(...)

```SetErrorFilter(RegEx)```，错误信息过滤。参数值：string类型。
被此正则表达式匹配的错误将不上传到日志系统,可多次调用设置多个（被过滤的日志，不写入 托管者 目录下 logs/robot  内的对应机器人ID 的数据库文件，防止频繁报错导致数据库文件膨胀）。

JavaScript范例：
```javascript
function main() {
    SetErrorFilter("502:|503:|tcp|character|unexpected|network|timeout|WSARecv|Connect|GetAddr|no such|reset|http|received|EOF|reused");
}
```
      
#### GetPid()

```GetPid()```，返回机器人进程ID。返回值：string类型。

JavaScript范例：
```javascript
function main(){
    var id = GetPid();
    Log(id);
}
```

#### GetLastError()

```GetLastError()```，获取最近一次出错信息,一般无需使用,因为程序会把出错信息自动上传到日志系统。返回值：string类型。

JavaScript范例：
```javascript
function main(){
    exchange.GetOrder("123");               // 因为不存在编号为123的订单，所以会出错
    var error = GetLastError();
    Log(error);
}
```

#### GetCommand()

```GetCommand()```，获取交互命令(utf-8)。获取策略交互界面发来的命令并清空,没有命令则返回null,返回的命令格式为“按钮名称:参数”,如果没有参数,则命令就是按钮名称。

JavaScript范例：
```javascript
function main(){
    while(true) { 
        var cmd = GetCommand(); 
        if (cmd) { 
            Log(cmd);
        }
        Sleep(1000); 
    }
}
```
    
#### Dial(...)

```Dial(Address, Timeout)```，原始的Socket访问,支持**tcp**,**udp**,**tls**,**unix**协议。参数值：```Address```为string类型，填入地址，```TimeOut```为超时时间，超时，```Dial(...)```函数返回空值，单位：秒。

Address参数详细说明:

|--|参数说明|
|-|-|
|设置Dial功能的参数|在正常的地址：wss://real.okex.com:10441/websocket?compress后以"\|"符号分隔，如果参数字符串中有```|```字符，则以"\|\|"作为分隔符号。各个参数之间用"&"连接，例如ss5代理和压缩参数一起设置：Dial("wss://baidu.com/stream\|proxy=socks5://xxx:9999&compress=gzip_raw&mode=recv")|
|用于ws协议时，数据压缩相关的参数：compress=参数值|compress为压缩方式，compress参数，可选gzip_raw,gzip等。OKEX的gzip方式非标准gzip。所以需要使用扩展的方式：gzip_raw，即在分隔符"\|"后添加设置compress=gzip_raw,用"&"符号和下一个mode参数分隔。|
|用于ws协议时，数据压缩相关的参数：mode=参数值|mode为模式，可选dual，send，recv三种。dual为双向，发送压缩数据，接收压缩数据。send为发送压缩数据。recv为接收压缩数据，本地解压缩。|
|用于设置socks5代理的相关参数：proxy=参数值|proxy为ss5代理设置，参数值格式：socks5://name:pwd@192.168.0.1:1080，name为ss5服务端用户名，pwd为ss5服务端登录密码，1080为ss5服务的端口|
|用于ws协议时，设置底层自动重连相关的参数：reconnect=参数值|reconnect为是否设置重连，reconnect=true为启用重连，不设置默认不重连|
|用于ws协议时，设置底层自动重连相关的参数：interval=参数值|interval为重试时间间隔，单位毫秒，interval=10000为重试间隔10秒，不设置默认1秒，即interval=1000|
|用于ws协议时，设置底层自动重连相关的参数：payload=参数值|payload为ws重连时需要发送的订阅消息，例如：payload=okok|

JavaScript范例：
```javascript
function main(){
    var client = Dial("tls://www.baidu.com:443");               // Dial支持tcp://,udp://,tls://,unix://协议,可加一个参数指定超时的秒数
    if (client) {
        client.write("GET / HTTP/1.1\nConnection: Closed\n\n"); // write可再跟一个数字参数指定超时,write返回成功发送的字节数
        while (true) {
            var buf = client.read();                            // read可再跟一个数字参数指定超时,单位：毫秒。返回null指出错或者超时或者socket已经关闭
            if (!buf) {
                 break;
            }
            Log(buf);
        }
        client.close();
    }
}
```

read函数支持以下参数:
* 不传参数指阻塞到有消息就返回,如`ws.read()`。
* 毫秒指定消息等待超时,如`ws.read(2000)`指定超时为两秒。
* 以下两个参数只对websocket有效：
  `-1`指不管有无消息,立即返回,如`ws.read(-1)`。
  `-2`指不管有无消息,立即返回,但只返回最新的消息,缓冲区的消息丢弃如`ws.read(-2)`。

```read()```函数缓冲区说明：
ws协议推送的来的数据，如果在策略```read()```函数调用之间时间间隔过长，就可能造成数据累积，这些数据储存在缓冲区。缓冲区数据结构为队列，上限2000个。超出2000后，最新的数据进入缓冲区，最旧的数据清除掉。

|read函数参数:|无参数|参数:-1|参数:-2|参数:2000,单位是ms|
|-|-|-|-|-|
|缓冲区已有数据|立即返回最旧数据|立即返回最旧数据|立即返回最新数据|立即返回最旧数据|
|缓冲区无数据|阻塞到有数据时返回|立即返回null|立即返回null|等待2000ms，无数据返回null,有数据则返回|
|ws连接断开，底层重连时|read()函数返回空字符串，即："",write()函数返回0，检测到该情况，可以使用close()函数关闭连接，如果设置了自动重连则不用关闭，系统底层会自动重连。||||

- 支持 wss (WebSocket) 协议

  JavaScript范例：
  ```javascript
  function main() {
      LogStatus("正在连接...");
      var client = Dial("wss://stream.binance.com:9443/ws/!ticker@arr");         // 访问币安的websocket接口
      if (!client) {
          Log("连接失败, 程序退出");
          return
      }
      Log("连接成功, 断线低层会自动重连")
      while (true) {
          var buf = client.read()      // read只返回调用read之后获取的数据。
          if (!buf) {
              break;
          }
          var table = {
              type: 'table',
              title: '行情图表',
              cols: ['币种', '最高', '最低', '买一', '卖一', '最后成交价', '成交量', '更新时间'],
              rows: []
          };
          var obj = JSON.parse(buf);
          _.each(obj, function(ticker) {
              table.rows.push([ticker.s, ticker.h, ticker.l, ticker.b, ticker.a, ticker.c, ticker.q, _D(ticker.E)])
          });
          LogStatus('`' + JSON.stringify(table) + '`')
      }
      client.close();
  }
  ```
  
  JavaScript范例：
  ```javascript
  function main(){
      /*
      wss://real.okex.com:10441/websocket
      websocket.send("{'event':'addChannel','channel':'ok_sub_spot_X_ticker'}");
      OKEx通过心跳机制解决这个问题。客户端每30秒发送一次心跳数据：{'event':'ping'}，
      服务器会响应客户端：{"event":"pong"}以此来表明客户端和服务端保持正常连接。
      如果客户端未接到服务端响应的心跳数据则需要客户端重新建立连接。
      */
  
      var ws = Dial("wss://real.okex.com:10441/websocket?compress=true|compress=gzip_raw&mode=recv")
      if(ws){
          ws.write("{'event':'addChannel','channel':'ok_sub_spot_btc_usdt_ticker'}")
          var pingCyc = 1000 * 20
          var lastPingTime = new Date().getTime()
          while(1){
              var nowTime = new Date().getTime()
              var ret = ws.read()
              Log("ret:", ret)
              if(nowTime - lastPingTime > pingCyc){
                  var retPing = ws.write("{'event':'ping'}")
                  lastPingTime = nowTime
                  Log("发送 ：{'event':'ping'} ", "#FF0000")
              }
              LogStatus("当前时间：", _D())
              Sleep(1000)
          }
          ws.close() 
      }
  }
  ```

#### HttpQuery(...)

```HttpQuery(Url, PostData, Cookies, Headers, IsReturnHeader)```，网络URL访问。参数值：都为string类型。

注意：
* ```HttpQuery()```函数只支持**JavaScript**语言。
* **Python**语言可以使用**urllib**库，直接发送http请求。

```HttpQuery()```主要用于访问交易所不需要签名的连接，如行情信息等公开接口。访问OKEX不需要签名的API的例子，返回值为JSON字符串，可用```JSON.parse()```函数解析。

JavaScript范例：
```javascript
function main(){
    // 一个GET访问不带参数的例子
    var CNY_Rate = JSON.parse(HttpQuery("https://www.okex.com/api/v1/exchange_rate.do"))
    Log(CNY_Rate)
    // 一个GET访问带参数的例子
    var ticker = JSON.parse(HttpQuery("https://www.xxx.com/api/v1/klines?symbol=btcusdt&period=60&num=100"))
}
```

获取一个Url的返回内容,如果第二个参数PostData为字符串```a=1&b=2&c=abc```形式，就以POST方式提交，其它PUT等方式提交```{method:'PUT', data:'a=1&b=2&c=abc'}``` 

PostData也可以是JSON字符串。
Cookies这个参数形式为：```a=10; b=20```，各参数用分号;间隔。
Headers这个参数形式为：```User-Agent: Mobile\nContent-Type: text/html```各参数用换行符\n间隔。

第二个参数PostData可以自定义方法比如:
```HttpQuery("http://www.abc.com", {method:'PUT', data:'a=1&b=2&c=abc'})```，注意：如果需要给HttpQuery函数设置超时时间，可以在```{method:'PUT', data:'a=1&b=2&c=abc'}```加入**timeout**属性（默认60秒）。

设置1秒钟超时：
```HttpQuery("http://www.abc.com", {method:'PUT', data:'a=1&b=2&c=abc', timeout:1000})```

传递**Cookie**字符串需要第三个参数，但不需要POST请将第二个参数置为null。
模拟测试的时候因为无法模拟访问URL，函数就返回固定字符串**Dummy Data**
可以用此接口发送短信，或者与其它API进行交互。

Get方法：```HttpQuery("http://www.baidu.com");```
Post方法：```HttpQuery("http://www.163.com", "a=1&b=2&c=abc");```
返回Header的调用范例：
```HttpQuery("http://www.baidu.com", null, "a=10; b=20", "User-Agent: Mobile\nContent-Type: text/html", true);  // will return {Header: HTTP Header, Body: HTML}```

- HttpQuery函数使用代理设置

  JavaScript范例：
  ```javascript
  function main() {
      // 本次设置代理并发送http请求，无用户名，无密码，此次http请求会通过代理发送
      HttpQuery("socks5://127.0.0.1:8889/http://www.baidu.com/")

      // 本次设置代理并发送http请求，输入用户名和密码，仅 HttpQuery 当前调用生效，之后再次调用 HttpQuery("http://www.baidu.com") 这样不会使用代理
      HttpQuery("socks5://username:password@127.0.0.1:8889/http://www.baidu.com/")
  }
  ```
    
#### Hash(...)

```Hash(Algo, OutputAlgo, Data)```，支持**md5**/**sha256**/**sha512**/**sha1**的哈希计算,只支持实盘。参数值：都为string类型。
第二个参数可设置为raw/hex/base64,分别指输出加密后的原始内容/hex编码过的/base64编码过的。

JavaScript范例：
```javascript
function main(){
    Log(Hash("md5", "hex", "hello")); 
    Log(Hash("sha512", "base64", "hello"));
}
```
    
#### HMAC(...)

```HMAC(Algo, OutputAlgo, Data, Key)```，支持**md5**/**sha256**/**sha512**/**sha1**的HMAC加密计算,只支持实盘。参数值：都为string类型。
第二个参数可设置为raw/hex/base64,分别指输出加密后的原始内容/hex编码过的/base64编码过的。

JavaScript范例：
```javascript
function main(){
    Log(HMAC("md5", "hex", "hello", "pass")); 
    Log(HMAC("sha512", "base64", "hello", "pass"));
}
```

#### UnixNano()

```UnixNano()```，返回纳秒级时间戳，如果需要获取毫秒级时间戳，可以使用如下代码:

JavaScript范例：
```javascript
function main() {
    var time = UnixNano() / 1000000;
    Log(_N(time, 0));
}
```
    
#### Unix()

```Unix()```，返回秒级别时间戳。
 
JavaScript范例：
```javascript
function main() {
    uint64_t t = Unix();
    Log(t);
}
```
    
#### GetOS()

```GetOS()```，返回托管者所在系统的信息。

JavaScript范例：
```javascript
function main() {
    Log("GetOS:", GetOS())
}
```

在MAC操作系统下运行的托管者。
日志输出：

> GetOS:darwin/amd64

darwin：Mac OS系统的名称。
      
#### MD5(String)

```MD5(String)```，参数值：**string**类型。

JavaScript范例：
```javascript
function main() {
    Log("MD5", MD5("hello world"))
}
```

日志输出：

> MD5 5eb63bbbe01eeed093cb22bb8f5acdc3

### 内置函数
#### _G(K, V)

```_G(K, V)```，可保存的全局字典。
KV表, 永久保存在本地文件，每个机器人单独一个数据库，重启或者托管者退出后一直存在，K必须为字符串，不区分大小写，V可以为任何可以JSON序列化的内容。

JavaScript范例：
```javascript
function main(){
    _G("num", 1);       // 设置一个全局变量num,值为1
    _G("num", "ok");    // 更改一个全局变量num,值为字符串ok
    _G("num", null);    // 删除全局变量num
    _G("num");          // 返回全局变量num的值
    _G();               // 返回当前机器人的ID
    _G(null);           // 删除所有全局变量
}
```
    
#### _D(Timestamp, Fmt)

```_D(Timestamp, Fmt)```，返回指定时间戳。参数值：**Timestamp**为数值类型，毫秒数。**Fmt**为string类型，**Fmt**默认为：```yyyy-MM-dd hh:mm:ss```，返回值：**string**类型。
返回指定时间戳(ms)字符串，不传任何参数就返回当前时间，例如：```_D()```或者```_D(1478570053241)```，默认格式为yyyy-MM-dd hh:mm:ss。

JavaScript范例：
```javascript
function main(){
    var time = _D();
    Log(time);
}
```

#### _N(Num, Precision)

```_N(Num, Precision)```，格式化一个浮点数。参数值，**Num**为**number**类型，**Precision**为整型**number**。返回值：number类型。
例如：```_N(3.1415, 2)```，将删除小数点两位以后的值，返回3.14。

JavaScript范例：
```javascript
function main(){
    var i = 3.1415;
    Log(i);
    var ii = _N(i, 2)
    Log(ii);
}
```

如果需要将小数点左边的N个位数都变为0，可以这么写:

JavaScript范例：
```javascript
function main(){
    var i = 1300;
    Log(i);
    var ii = _N(i, -3)
    Log(ii);             // 查看日志得知为1000
}
```

#### _C(...)

```_C(function, args…)```，重试函数。

会一直调用指定函数到成功返回(函数返回null或者false会重试),比如```_C(exchange.GetTicker)```,默认重试间隔为3秒,可以调用```_CDelay(...)```函数来控制重试间隔，比如```_CDelay(1000)```,指改变_C函数重试间隔为1秒,建议：
* exchange.GetTicker()
* exchange.GetDepth()
* exchange.GetTrade()
* exchange.GetRecords()
* exchange.GetAccount()
* exchange.GetOrders()
* exchange.GetOrder()
都通过```_C(...)```来调用，以防出错。

JavaScript范例：
```javascript
function main(){
    var ticker = _C(exchange.GetTicker);
    var depth = _C(exchange.GetDepth);
    Log(ticker);
    Log(depth);
}
```

对于有参数的函数，使用```_C(...)```容错时：

JavaScript范例：
```javascript
function main(){
    var records = _C(exchange.GetRecords, PERIOD_D1)
    Log(records)
}
```

也可以用于自定义函数：

JavaScript范例：
```javascript
var test = function(a, b){
    var time = new Date().getTime() / 1000
    if(time % b == 3){
        Log("符合条件！", "#FF0000")
        return true
    }
    Log("重试！", "#FF0000")
    return false
}

function main(){
    var ret = _C(test, 1, 5)
    Log(ret)
}
```
      
#### _T(...)

JavaScript范例：
```javascript
function main() {
    Log(_T("当前语言|Current language"), _T("英语|English"))    // 打印_T函数的返回值时，会根据当前发明者平台（FMZ.COM）网站设置的语言，自动显示为英语或者中文
}
```
    
#### _Cross(Arr1, Arr2)

```_Cross(Arr1, Arr2)```，返回数组**arr1**与**arr2**的交叉周期数。正数为上穿周期，负数表示下穿的周期，0指当前价格一样。参数值：**number**数组。

具体使用说明：[内置函数_Cross分析及使用说明](https://www.fmz.com/bbs-topic/1140)

#### 自定义颜色

每个消息字符串都可以用```#ff0000```这样的RGB值结尾,代表需要显示的前景色,如果为```#ff0000112233```这样的格式,则后六后代表背景色。

颜色十六进制图：
![](https://dn-filebox.qbox.me/ea159094d81dc997c563b7244885f4de723c9453.jpg)

JavaScript范例：
```javascript
function main() {
    Log("红色", "#FF0000")
}
```

### 网络设置  
#### exchange.SetProxy(...)

切换为代理服务器访问交易所。该函数无返回值（用变量获取，获取的是undefined），如果代理设置失败，在调用接口时，会返回空值。仅限**rest**协议。
每个交易所对象```exchanges[n]```可以设置一个代理，设置代理后，访问交易所接口都会通过代理去访问。

以主交易所对象```exchange```即：第一个添加的交易所对象,即：```exchanges[0]```为例：
- 设置代理，无用户名，无密码：```exchange.SetProxy("socks5://127.0.0.1:8889")```
- 设置代理，输入用户名和密码：```exchange.SetProxy("socks5://username:password@127.0.0.1:8889")```
- 切换为正常模式，不使用代理：```exchange.SetProxy("")```
        
#### exchange.SetTimeout(...)

参数**Millisecond**为毫秒数值。
仅限**rest**协议，用于设置rest请求时的超时时间，只用设置一次即可生效。
例如：```exchange.SetTimeout(3000)```，设置```exchange```交易所对象，发送rest请求开始计时，超过3秒，超时返回null。

注意：
* 参数是毫秒，1000毫秒等于1秒
* 只用设置一次。
* 仅限**rest**协议。

### C++策略编写特殊事项    
```C++``` 编写策略和```JavaScript```编写策略区别
**FMZ API**接口返回数据的区别，举例```exchange.GetTicker()```获取行情API：

- JavaScript
  ```exchange.GetTicker()```返回一个对象，如果调用失败（交易所服务器问题、网络问题等等）返回null。
  
  JavaScript范例：
  ```javascript
  function main() {
      var ticker = exchange.GetTicker()
      if (ticker){                          // 判断exchange.GetTicker函数是否调用失败，返回null
          Log(ticker)
      }
  }
  ```
  
- C++ 
  exchange.GetTicker()返回一个对象，如果调用失败，返回的还是一个对象，和正常返回的对象是通过一个属性来区别。

  C++范例：
  ```c++
  void main() {
      auto ticker = exchange.GetTicker();
      if (ticker.Valid) {                   // 判断exchange.GetTicker()函数是否调用失败，返回的对象中Valid属性是否是false
          Log(ticker);
      }
  }
  ```
    
C++策略中的```main()```函数与标准C11中```main()```函数的区别
C11中的C++程序入口函数```main()```返回值为int类型，在FMZ的C++策略中，策略的启动函数也是```main()```函数，不过这两者并非是同一个函数，只是同名而已。并且FMZ的C++策略中```main()```函数的返回值是```void```类型。

C++范例：
```c++
void main() {
    if (!Test("c++")) {
        Panic("请下载最新版本托管者");
    }
    // 所有的对像返回用Valid来判断是否有效
    LogProfitReset();
    LogReset();
    Log(_N(9.12345, 2));
    Log("use _C", _C(exchange.GetTicker), _C(exchange.GetAccount));
}
```

# **指标函数**
**调用指标函数时需要加上```TA.```或者```talib.```前缀**
  
使用例子（伪代码）：

```javascript
function main(){
    var records = exchange.GetRecords();
    var macd = TA.MACD(records);
    var atr = TA.ATR(records, 14);
    // 打印出最后一排值。
    Log(macd[0][records.length-1], macd[1][records.length-1],
    macd[2][records.length-1]);
    Log(atr[atr.length-1]);
    Log(talib.MACD(records));
    Log(talib.MACD(records, 12, 26, 9));
    Log(talib.OBV(records));
    // talib也可以传入数字数组,依次传入即可。
    // 如: OBV(Records[Close],Records[Volume]), 需要Close, Volume两个数组参数。
    Log(talib.OBV([1,2,3], [7.1, 6.2, 3,3]));
    // 也可以直接传入包含Close, Volume属性的records数组。
    Log(talib.OBV(records));
    Log(TA.Highest(records, 30, 'High'));
    Log(TA.Highest([1,2,3,4], 0));
    // 针对Python, 系统扩展了GetRecords返回的数组的属性, 增加了Open, High, Low, Close, Volume, 方便talib调用, 如：
    talib.MACD(records.Close); // Close属性会返回records所有成员的Close属性做为numpy数组传给talib, 其它的属性同样这样调用
    math.std([1,2,3,4,5]);
    _.map([1, 2, 3], function(num){ return num * 3; });
}
```

以下参数中的数据均为```exchange.GetRecoreds(Period)```获得的数据。
注意```records```的长度，当长度不足时将返回null。

## TA-常用指标优化库
  
### MACD,指数平滑异同平均线

```TA.MACD(数据, 快周期, 慢周期, 信号周期)```，默认参数为(12, 26, 9), 返回二维数组, 分别是```[DIF, DEA, MACD]```。

JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M15);             // 可以填入不同k线周期，比如PERIOD_M1,PERIOD_M30,PERIOD_H1......
    var macd = TA.MACD(records, 12, 26, 9);
    Log("DIF:", macd[0], "DEA:", macd[1], "MACD:", macd[2]);   // 观看日志可得知返回三个数组，分别对应DIF,DEA,MACD
}
```

### KDJ,随机指标

```TA.KDJ(数据, 周期1, 周期2, 周期3)```，默认参数为(9, 3, 3), 返回二维数组, 分别是```[K, D, J]```。

JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M15);
    var kdj = TA.KDJ(records, 9, 3, 3);
    Log("k:", kdj[0], "d:", kdj[1], "j:", kdj[2]);
}
```
  
### RSI,强弱指标

```TA.RSI(数据, 周期)```，默认参数为14, 返回一个一维数组。

JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30);
    var rsi = TA.RSI(records, 14);
    Log(rsi);
}
```
  
### ATR,平均真实波幅

```TA.ATR(数据, 周期)```，ATR(数据, 周期), 默认参数为14, 返回一个一维数组。

JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30);
    var atr = TA.ATR(records, 14);
    Log(atr);
}
```

### OBV,能量潮

```TA.OBV(数据)```，返回一个一维数组。

JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30);
    var obv = TA.OBV(records);
    Log(obv);
}
```

### MA,移动平均线

```TA.MA(数据, 周期)```，MA(数据, 周期), 默认参数为9, 返回一个一维数组。

JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30);
    var ma = TA.MA(records, 14);
    Log(ma);
}
```

### EMA,指数平均数指标

```TA.EMA(数据, 周期)```，指数平均数指标。默认参数为9, 返回一个一维数组。
  
JavaScript范例：
```javascript
function main(){
    var records = exchange.GetRecords()
    if (records && records.length > 9) {
        var ema = TA.EMA(records, 9)          // K线bar数量满足指标计算周期
    }
}
```

### BOLL,布林带

```TA.BOLL(数据, 周期, 乘数)```，BOLL(数据, 周期, 乘数)，布林线指标，默认参数为(20, 2) 返回一个二维数组```[上线, 中线, 下线]```。

JavaScript范例：
```javascript
function main() {
    var records = exchange.GetRecords()
    if(records && records.length > 20) {
        var boll = TA.BOLL(records, 20, 2)
        var upLine = boll[0]
        var midLine = boll[1]
        var downLine = boll[2]
    }
}
```

### Alligator,Alligator Indicator

```TA.Alligator(数据, 下颚周期,牙齿周期,上唇周期)```，Alligator(数据, 下颚周期,牙齿周期,上唇周期), 鳄鱼线指标, 默认参数为(13,8,5) 返回一个二维数组```[下颚,牙齿,上唇]```。

### CMF,Chaikin Money Flow

```TA.CMF(数据, 周期)```，蔡金货币流量指标，CMF(数据, 周期)，默认周期参数为20，返回一个一维数组。

### Highest,周期最高价

```TA.Highest(数据, 周期, 属性)```，返回最近周期内的最大值(不包含当前Bar)，如```TA.Highest(records, 30, 'High')```，如果周期为0指所有, 如属性不指定则视数据为普通数组，返回一个价格（数值类型）。

### Lowest,周期最低价

```TA.Lowest(数据, 周期, 属性)```，返回最近周期内的最小值(不包含当前Bar)，如```TA.Lowest(records, 30, 'Low')```，如果周期为0指所有，如属性不指定则视数据为普通数组。返回一个价格（数值类型）。
    
C++策略中```TA.Highest(...)```、```TA.Lowest(...)```的使用需注意，```Highest```、```Lowest```函数各自只有2个参数，并且第一个参数，传入的不是 ```auto r = exchange.GetRecords()```函数返回值，需要调用```r```的方法传入具体属性数据，例如：传入```r.Close()```收盘价数据。
```Close```、```High```、```Low```、```Open```、```Volume```，如同```r.Close()```调用方式。
  
C++范例：
```c++
void main() { 
    Records r;
    r.Valid = true;
    for (auto i = 0; i < 10; i++) {
        Record ele;
        ele.Time = i * 100000;
        ele.High = i * 10000;
        ele.Low = i * 1000;
        ele.Close = i * 100;
        ele.Open = i * 10;
        ele.Volume = i * 1;
        r.push_back(ele);
    }

    for(int j = 0; j < r.size(); j++){
        Log(r[j]);
    }

    auto highest = TA.Highest(r.Close(), 8);   // 注意：第一个参数传入的不是r，需要调用r.Close()
    Log(highest);                     
}
```

## 附带的第三方库
    
#### JavaScript 

- http://mathjs.org/
- http://mikemcl.github.io/decimal.js/
- http://underscorejs.org/
- http://ta-lib.org/

#### C++

- https://nlohmann.github.io/json/
  
  **JSON**
  > There are myriads of JSON libraries out there, and each may even have its reason to exist.
  > Our class had these design goals:
  > - Intuitive syntax. In languages such as Python, JSON feels like a first class data type.
  >   We used all the operator magic of modern C++ to achieve the same feeling in your code. 
  >   Check out the examples below and you'll know what I mean.
  >   ...
        
## talib库里面的函数指标

以下函数的参数中```Records[Close]```代表传入的k线数据中的收盘价。
```Array()```代表数组，```Array(outInteger)```代表返回的是整型数据数组。

```CCI```指标调用范例**Python**代码：
```python
import talib
def main():
    records = exchange.GetRecords()
    cci = talib.CCI(records.High, records.Low, records.Close, 14)   # 14这个参数可以缺省。
    Log(cci)
```
    
- Pattern Recognition模式识别

  |指标|描述|
  |:-|:-|
  |CDL2CROWS|Two Crows (K线图--两只乌鸦)|
  ||CDL2CROWS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDL3BLACKCROWS|Three Black Crows (K线图--3只黑乌鸦)|
  ||CDL3BLACKCROWS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDL3INSIDE|Three Inside Up/Down (K线图:3内上下震荡)|
  ||CDL3INSIDE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDL3LINESTRIKE|Three-Line Strike  (K线图:3线震荡)|
  ||CDL3LINESTRIKE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDL3OUTSIDE|Three Outside Up/Down (K线图:3外下震荡)|
  ||CDL3OUTSIDE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDL3STARSINSOUTH|Three Stars In The South (K线图:南方三星)|
  ||CDL3STARSINSOUTH(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDL3WHITESOLDIERS|Three Advancing White Soldiers (K线图:三白兵)|
  ||CDL3WHITESOLDIERS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLABANDONEDBABY|Abandoned Baby (K线图:弃婴)|
  ||CDLABANDONEDBABY(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)|
  |CDLADVANCEBLOCK|Advance Block (K线图:推进)|
  ||CDLADVANCEBLOCK(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLBELTHOLD|Belt-hold (K线图:带住)|
  ||CDLBELTHOLD(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLBREAKAWAY|Breakaway (K线图:分离)|
  ||CDLBREAKAWAY(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLCLOSINGMARUBOZU|Closing Marubozu (K线图:收盘光头光脚)|
  ||CDLCLOSINGMARUBOZU(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLCONCEALBABYSWALL|Concealing Baby Swallow (K线图:藏婴吞没形态)|
  ||CDLCONCEALBABYSWALL(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLCOUNTERATTACK|Counterattack (K线图:反击)|
  ||CDLCOUNTERATTACK(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLDARKCLOUDCOVER|Dark Cloud Cover (K线图:乌云盖)|
  ||CDLDARKCLOUDCOVER(Records[Open,High,Low,Close],Penetration = 0.5) = Array(outInteger)|
  |CDLDOJI|Doji (K线图:十字星 )|
  ||CDLDOJI(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLDOJISTAR|Doji Star (K线图:十字星)|
  ||CDLDOJISTAR(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLDRAGONFLYDOJI|Dragonfly Doji (K线图:蜻蜓十字星)|
  ||CDLDRAGONFLYDOJI(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLENGULFING|Engulfing Pattern (K线图:吞没)|
  ||CDLENGULFING(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLEVENINGDOJISTAR|Evening Doji Star (K线图:黄昏十字星)|
  ||CDLEVENINGDOJISTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)|
  |CDLEVENINGSTAR|Evening Star (K线图:黄昏之星)|
  ||CDLEVENINGSTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)|
  |CDLGAPSIDESIDEWHITE|Up/Down-gap side-by-side white lines (K线图:上/下间隙并排的白色线条)|
  ||CDLGAPSIDESIDEWHITE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLGRAVESTONEDOJI|Gravestone Doji (K线图:墓碑十字线)|
  ||CDLGRAVESTONEDOJI(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHAMMER|Hammer (K线图:锤)|
  ||CDLHAMMER(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHANGINGMAN|Hanging Man (K线图:吊人)|
  ||CDLHANGINGMAN(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHARAMI|Harami Pattern (K线图:阴阳线)|
  ||CDLHARAMI(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHARAMICROSS|Harami Cross Pattern (K线图:交叉阴阳线)|
  ||CDLHARAMICROSS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHIGHWAVE|High-Wave Candle (K线图:长脚十字线 )|
  ||CDLHIGHWAVE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHIKKAKE|Hikkake Pattern (K线图:陷阱)|
  ||CDLHIKKAKE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHIKKAKEMOD|Modified Hikkake Pattern (K线图:改良的陷阱)|
  ||CDLHIKKAKEMOD(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLHOMINGPIGEON|Homing Pigeon (K线图:信鸽)|
  ||CDLHOMINGPIGEON(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLIDENTICAL3CROWS|Identical Three Crows (K线图:相同的三只乌鸦)|
  ||CDLIDENTICAL3CROWS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLINNECK|In-Neck Pattern (K线图:颈纹)|
  ||CDLINNECK(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLINVERTEDHAMMER|Inverted Hammer (K线图:倒锤)|
  ||CDLINVERTEDHAMMER(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLKICKING|Kicking (K线图:踢)|
  ||CDLKICKING(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLKICKINGBYLENGTH|Kicking - bull/bear determined by the longer marubozu (K线图:踢牛/踢熊)|
  ||CDLKICKINGBYLENGTH(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLLADDERBOTTOM|Ladder Bottom (K线图:梯底)|
  ||CDLLADDERBOTTOM(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLLONGLEGGEDDOJI|Long Legged Doji (K线图:长腿十字线)|
  ||CDLLONGLEGGEDDOJI(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLLONGLINE|Long Line Candle (K线图:长线)|
  ||CDLLONGLINE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLMARUBOZU|Marubozu (K线图:光头光脚 )|
  ||CDLMARUBOZU(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLMATCHINGLOW|Matching Low (K线图:匹配低)|
  ||CDLMATCHINGLOW(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLMATHOLD|Mat Hold (K线图:垫住)|
  ||CDLMATHOLD(Records[Open,High,Low,Close],Penetration = 0.5) = Array(outInteger)|
  |CDLMORNINGDOJISTAR|Morning Doji Star (K线图:早晨十字星)|
  ||CDLMORNINGDOJISTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)|
  |CDLMORNINGSTAR|Morning Star (K线图:晨星)|
  ||CDLMORNINGSTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)|
  |CDLONNECK|On-Neck Pattern (K线图:颈型)|
  ||CDLONNECK(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLPIERCING|Piercing Pattern (K线图:穿孔模式)|
  ||CDLPIERCING(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLRICKSHAWMAN|Rickshaw Man (K线图:车夫)|
  ||CDLRICKSHAWMAN(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLRISEFALL3METHODS|Rising/Falling Three Methods (K线图:上升/下降三法)|
  ||CDLRISEFALL3METHODS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLSEPARATINGLINES|Separating Lines (K线图:分割线)|
  ||CDLSEPARATINGLINES(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLSHOOTINGSTAR|Shooting Star (K线图:流星)|
  ||CDLSHOOTINGSTAR(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLSHORTLINE|Short Line Candle (K线图:短线)|
  ||CDLSHORTLINE(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLSPINNINGTOP|Spinning Top (K线图:陀螺)|
  ||CDLSPINNINGTOP(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLSTALLEDPATTERN|Stalled Pattern (K线图:停滞模式)|
  ||CDLSTALLEDPATTERN(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLSTICKSANDWICH|Stick Sandwich (K线图:棍子三明治)|
  ||CDLSTICKSANDWICH(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLTAKURI|Takuri (Dragonfly Doji with very long lower shadow) (K线图:托里)|
  ||CDLTAKURI(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLTASUKIGAP|Tasuki Gap (K线图:翼隙)|
  ||CDLTASUKIGAP(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLTHRUSTING|Thrusting Pattern (K线图:推模式)|
  ||CDLTHRUSTING(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLTRISTAR|Tristar Pattern (K线图:三星模式)|
  ||CDLTRISTAR(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLUNIQUE3RIVER|Unique 3 River (K线图:独特的3河)|
  ||CDLUNIQUE3RIVER(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLUPSIDEGAP2CROWS|Upside Gap Two Crows (K线图:双飞乌鸦)|
  ||CDLUPSIDEGAP2CROWS(Records[Open,High,Low,Close]) = Array(outInteger)|
  |CDLXSIDEGAP3METHODS|Upside/Downside Gap Three Methods (K线图:上行/下行缺口三方法)|
  ||CDLXSIDEGAP3METHODS(Records[Open,High,Low,Close]) = Array(outInteger)|

- Volume Indicators 量指标

  |指标|描述|
  |:-|:-|
  |AD|Chaikin A/D Line (线随机指标)|
  ||AD(Records[High,Low,Close,Volume]) = Array(outReal)|
  |ADOSC|Chaikin A/D Oscillator (佳庆指标)|
  ||ADOSC(Records[High,Low,Close,Volume],Fast Period = 3,Slow Period = 10) = Array(outReal)|
  |OBV|On Balance Volume (能量潮)|
  ||OBV(Records[Close],Records[Volume]) = Array(outReal)|

- Math Transform 数学变换

  |指标|描述|
  |:-|:-|
  |ACOS|Vector Trigonometric ACos (反余弦函数)|
  ||ACOS(Records[Close]) = Array(outReal)|
  |ASIN|Vector Trigonometric ASin (反正弦函数)|
  ||ASIN(Records[Close]) = Array(outReal)|
  |ATAN|Vector Trigonometric ATan (反正切函数)|
  ||ATAN(Records[Close]) = Array(outReal)|
  |CEIL|Vector Ceil (取整函数)|
  ||CEIL(Records[Close]) = Array(outReal)|
  |COS|Vector Trigonometric Cos (余弦函数)|
  ||COS(Records[Close]) = Array(outReal)|
  |COSH|Vector Trigonometric Cosh (双曲余弦值)|
  ||COSH(Records[Close]) = Array(outReal)|
  |EXP|Vector Arithmetic Exp (指数函数)|
  ||EXP(Records[Close]) = Array(outReal)|
  |FLOOR|Vector Floor (向下取整)|
  ||FLOOR(Records[Close]) = Array(outReal)|
  |LN|Vector Log Natural (自然对数)|
  ||LN(Records[Close]) = Array(outReal)|
  |LOG10|Vector Log10 (对数函数)|
  ||LOG10(Records[Close]) = Array(outReal)|
  |SIN|Vector Trigonometric Sin (正弦值)|
  ||SIN(Records[Close]) = Array(outReal)|
  |SINH|Vector Trigonometric Sinh (双曲正弦函数)|
  ||SINH(Records[Close]) = Array(outReal)|
  |SQRT|Vector Square Root (平方根)|
  ||SQRT(Records[Close]) = Array(outReal)|
  |TAN|Vector Trigonometric Tan (正切)|
  ||TAN(Records[Close]) = Array(outReal)|
  |TANH|Vector Trigonometric Tanh (双曲正切函数)|
  ||TANH(Records[Close]) = Array(outReal)|

- Math Operators 数学运算符

  |指标|描述|
  |:-|:-|
  |MAX|Highest value over a specified period (最大值)|
  ||MAX(Records[Close],Time Period = 30) = Array(outReal)|
  |MAXINDEX|Index of highest value over a specified period (最大值索引)|
  ||MAXINDEX(Records[Close],Time Period = 30) = Array(outInteger)|
  |MIN|Lowest value over a specified period (最小值)|
  ||MIN(Records[Close],Time Period = 30) = Array(outReal)|
  |MININDEX|Index of lowest value over a specified period (最小值索引)|
  ||MININDEX(Records[Close],Time Period = 30) = Array(outInteger)|
  |MINMAX|Lowest and highest values over a specified period (最小最大值)|
  ||MINMAX(Records[Close],Time Period = 30) = [Array(outMin),Array(outMax)]|
  |MINMAXINDEX|Indexes of lowest and highest values over a specified period (最小最大值索引)|
  ||MINMAXINDEX(Records[Close],Time Period = 30) = [Array(outMinIdx),Array(outMaxIdx)]|
  |SUM|Summation (求和)|
  ||SUM(Records[Close],Time Period = 30) = Array(outReal)|

- Cycle Indicators 循环指标

  |指标|描述|
  |:-|:-|
  |HT_DCPERIOD|Hilbert Transform - Dominant Cycle Period (希尔伯特变换, 主周期)|
  ||HT_DCPERIOD(Records[Close]) = Array(outReal)|
  |HT_DCPHASE|Hilbert Transform - Dominant Cycle Phase (希尔伯特变换,主阶段)|
  ||HT_DCPHASE(Records[Close]) = Array(outReal)|
  |HT_PHASOR|Hilbert Transform - Phasor Components (希尔伯特变换,相成分)|
  ||HT_PHASOR(Records[Close]) = [Array(outInPhase),Array(outQuadrature)]|
  |HT_SINE|Hilbert Transform - SineWave (希尔伯特变换,正弦波)|
  ||HT_SINE(Records[Close]) = [Array(outSine),Array(outLeadSine)]|
  |HT_TRENDMODE|Hilbert Transform - Trend vs Cycle Mode (希尔伯特变换-趋势与周期模式)|
  ||HT_TRENDMODE(Records[Close]) = Array(outInteger)|

- Volatility Indicators 波动性指标

  |指标|描述|
  |:-|:-|
  |ATR|Average True Range (平均真实波幅)|
  ||ATR(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |NATR|Normalized Average True Range (归一化平均值范围)|
  ||NATR(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |TRANGE|True Range (真实范围)|
  ||TRANGE(Records[High,Low,Close]) = Array(outReal)|

- Overlap Studies 重叠的研究

  |指标|描述|
  |:-|:-|
  |BBANDS|Bollinger Bands (布林带)|
  ||BBANDS(Records[Close],Time Period = 5,Deviations up = 2,Deviations down = 2,MA Type = 0) = [Array(outRealUpperBand),Array(outRealMiddleBand),Array(outRealLowerBand)]|
  |DEMA|Double Exponential Moving Average (双指数移动平均线)|
  ||DEMA(Records[Close],Time Period = 30) = Array(outReal)|
  |EMA|Exponential Moving Average (指数移动平均线)|
  ||EMA(Records[Close],Time Period = 30) = Array(outReal)|
  |HT_TRENDLINE|Hilbert Transform - Instantaneous Trendline (希尔伯特变换,瞬时趋势)|
  ||HT_TRENDLINE(Records[Close]) = Array(outReal)|
  |KAMA|Kaufman Adaptive Moving Average (适应性移动平均线)|
  ||KAMA(Records[Close],Time Period = 30) = Array(outReal)|
  |MA|Moving average (移动平均线)|
  ||MA(Records[Close],Time Period = 30,MA Type = 0) = Array(outReal)|
  |MAMA|MESA Adaptive Moving Average (MESA 移动平均线)|
  ||MAMA(Records[Close],Fast Limit = 0.5,Slow Limit = 0.05) = [Array(outMAMA),Array(outFAMA)]|
  |MIDPOINT|MidPoint over period (中点)|
  ||MIDPOINT(Records[Close],Time Period = 14) = Array(outReal)|
  |MIDPRICE|Midpoint Price over period (中点价格)|
  ||MIDPRICE(Records[High,Low],Time Period = 14) = Array(outReal)|
  |SAR|Parabolic SAR (抛物线转向)|
  ||SAR(Records[High,Low],Acceleration Factor = 0.02,AF Maximum = 0.2) = Array(outReal)|
  |SAREXT|Parabolic SAR - Extended (增强型抛物线转向)|
  ||SAREXT(Records[High,Low],Start Value = 0,Offset on Reverse = 0,AF Init Long = 0.02,AF Long = 0.02,AF Max Long = 0.2,AF Init Short = 0.02,AF Short = 0.02,AF Max Short = 0.2) = Array(outReal)|
  |SMA|Simple Moving Average (简单移动平均)|
  ||SMA(Records[Close],Time Period = 30) = Array(outReal)|
  |T3|Triple Exponential Moving Average (T3) (三指数移动平均)|
  ||T3(Records[Close],Time Period = 5,Volume Factor = 0.7) = Array(outReal)|
  |TEMA|Triple Exponential Moving Average (三指数移动平均)|
  ||TEMA(Records[Close],Time Period = 30) = Array(outReal)|
  |TRIMA|Triangular Moving Average (三指数移动平均)|
  ||TRIMA(Records[Close],Time Period = 30) = Array(outReal)|
  |WMA|Weighted Moving Average (加权移动平均)|
  ||WMA(Records[Close],Time Period = 30) = Array(outReal)|

- Statistic Functions 统计功能

  |指标|描述|
  |:-|:-|
  |LINEARREG|Linear Regression (线性回归)|
  ||LINEARREG(Records[Close],Time Period = 14) = Array(outReal)|
  |LINEARREG_ANGLE|Linear Regression Angle (线性回归的角度)|
  ||LINEARREG_ANGLE(Records[Close],Time Period = 14) = Array(outReal)|
  |LINEARREG_INTERCEPT|Linear Regression Intercept (线性回归截距)|
  ||LINEARREG_INTERCEPT(Records[Close],Time Period = 14) = Array(outReal)|
  |LINEARREG_SLOPE|Linear Regression Slope (线性回归斜率)|
  ||LINEARREG_SLOPE(Records[Close],Time Period = 14) = Array(outReal)|
  |STDDEV|Standard Deviation (标准偏差)|
  ||STDDEV(Records[Close],Time Period = 5,Deviations = 1) = Array(outReal)|
  |TSF|Time Series Forecast (时间序列预测)|
  ||TSF(Records[Close],Time Period = 14) = Array(outReal)|
  |VAR|Variance (方差)|
  ||VAR(Records[Close],Time Period = 5,Deviations = 1) = Array(outReal)|

- Momentum Indicators 动量指标

  |指标|描述|
  |:-|:-|
  |ADX|Average Directional Movement Index (平均趋向指数)|
  ||ADX(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |ADXR|Average Directional Movement Index Rating (评估指数)|
  ||ADXR(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |APO|Absolute Price Oscillator (绝对价格振荡指数)|
  ||APO(Records[Close],Fast Period = 12,Slow Period = 26,MA Type = 0) = Array(outReal)|
  |AROON|Aroon (阿隆指标)|
  ||AROON(Records[High,Low],Time Period = 14) = [Array(outAroonDown),Array(outAroonUp)]|
  |AROONOSC|Aroon Oscillator (阿隆震荡线)|
  ||AROONOSC(Records[High,Low],Time Period = 14) = Array(outReal)|
  |BOP|Balance Of Power (均势指标)|
  ||BOP(Records[Open,High,Low,Close]) = Array(outReal)|
  |CCI|Commodity Channel Index (顺势指标)|
  ||CCI(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |CMO|Chande Momentum Oscillator (钱德动量摆动指标)|
  ||CMO(Records[Close],Time Period = 14) = Array(outReal)|
  |DX|Directional Movement Index (动向指数)|
  ||DX(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |MACD|Moving Average Convergence/Divergence (指数平滑移动平均线)|
  ||MACD(Records[Close],Fast Period = 12,Slow Period = 26,Signal Period = 9) = [Array(outMACD),Array(outMACDSignal),Array(outMACDHist)]|
  |MACDEXT|MACD with controllable MA type (MA型可控 MACD)|
  ||MACDEXT(Records[Close],Fast Period = 12,Fast MA = 0,Slow Period = 26,Slow MA = 0,Signal Period = 9,Signal MA = 0) = [Array(outMACD),Array(outMACDSignal),Array(outMACDHist)]|
  |MACDFIX|Moving Average Convergence/Divergence Fix 12/26 (移动平均收敛/发散修复12/26)|
  ||MACDFIX(Records[Close],Signal Period = 9) = [Array(outMACD),Array(outMACDSignal),Array(outMACDHist)]|
  |MFI|Money Flow Index (货币流量指数)|
  ||MFI(Records[High,Low,Close,Volume],Time Period = 14) = Array(outReal)|
  |MINUS_DI|Minus Directional Indicator (负向指标)|
  ||MINUS_DI(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |MINUS_DM|Minus Directional Movement (负向运动)|
  ||MINUS_DM(Records[High,Low],Time Period = 14) = Array(outReal)|
  |MOM|Momentum (动量)|
  ||MOM(Records[Close],Time Period = 10) = Array(outReal)|
  |PLUS_DI|Plus Directional Indicator (更向指示器)|
  ||PLUS_DI(Records[High,Low,Close],Time Period = 14) = Array(outReal)|
  |PLUS_DM|Plus Directional Movement (定向运动)|
  ||PLUS_DM(Records[High,Low],Time Period = 14) = Array(outReal)|
  |PPO|Percentage Price Oscillator (价格振荡百分比)|
  ||PPO(Records[Close],Fast Period = 12,Slow Period = 26,MA Type = 0) = Array(outReal)|
  |ROC|Rate of change : ((price/prevPrice)-1)*100 (变动率指标)|
  ||ROC(Records[Close],Time Period = 10) = Array(outReal)|
  |ROCP|Rate of change Percentage: (price-prevPrice)/prevPrice (价格变化率)|
  ||ROCP(Records[Close],Time Period = 10) = Array(outReal)|
  |ROCR|Rate of change ratio: (price/prevPrice) (价格变化率)|
  ||ROCR(Records[Close],Time Period = 10) = Array(outReal)|
  |ROCR100|Rate of change ratio 100 scale: (price/prevPrice)*100 (价格变化率)|
  ||ROCR100(Records[Close],Time Period = 10) = Array(outReal)|
  |RSI|Relative Strength Index (相对强弱指标)|
  ||RSI(Records[Close],Time Period = 14) = Array(outReal)|
  |STOCH|Stochastic (STOCH指标)|
  ||STOCH(Records[High,Low,Close],Fast-K Period = 5,Slow-K Period = 3,Slow-K MA = 0,Slow-D Period = 3,Slow-D MA = 0) = [Array(outSlowK),Array(outSlowD)]|
  |STOCHF|Stochastic Fast (快速STOCH指标)|
  ||STOCHF(Records[High,Low,Close],Fast-K Period = 5,Fast-D Period = 3,Fast-D MA = 0) = [Array(outFastK),Array(outFastD)]|
  |STOCHRSI|Stochastic Relative Strength Index (随机强弱指数)|
  ||STOCHRSI(Records[Close],Time Period = 14,Fast-K Period = 5,Fast-D Period = 3,Fast-D MA = 0) = [Array(outFastK),Array(outFastD)]|
  |TRIX|1-day Rate-Of-Change (ROC) of a Triple Smooth EMA (三重指数平滑平均线)|
  ||TRIX(Records[Close],Time Period = 30) = Array(outReal)|
  |ULTOSC|Ultimate Oscillator (极限振子)|
  ||ULTOSC(Records[High,Low,Close],First Period = 7,Second Period = 14,Third Period = 28) = Array(outReal)|
  |WILLR|Williams' %R (威廉指标)|
  ||WILLR(Records[High,Low,Close],Time Period = 14) = Array(outReal)|

- Price Transform 价格指标

  |指标|描述|
  |:-|:-|
  |AVGPRICE|Average Price (平均价格)|
  ||AVGPRICE(Records[Open,High,Low,Close]) = Array(outReal)|
  |MEDPRICE|Median Price (中位数价格)|
  ||MEDPRICE(Records[High,Low]) = Array(outReal)|
  |TYPPRICE|Typical Price (典型价格)|
  ||TYPPRICE(Records[High,Low,Close]) = Array(outReal)|
  |WCLPRICE|Weighted Close Price (加权收盘价)|
  ||WCLPRICE(Records[High,Low,Close]) = Array(outReal)|

# 研究环境
> Jupyter Notebook 的本质是一个 Web 应用程序，便于创建和共享文学化程序文档，支持实时代码，数学方程，可视化和 markdown。 用途包括：数据清理和转换，数值模拟，统计建模，机器学习等等。

发明者量化交易平台「研究环境」集成了 ```Jupyter Notebook```，对于研究策略逻辑，建模算法，分析程序流程提供了非常方便的研究环境。

在「控制中心」点击「研究环境」即可跳转。

![](https://www.fmz.com/upload/asset/16252406cbb68383cb45.png)

研究环境页面：

![](https://www.fmz.com/upload/asset/168b97f83b774f696c38.png)

选择使用```Python3```作为研究环境代码语言。

![](https://www.fmz.com/upload/asset/16dbb18553b937fe736e.png)

## get_bars函数获取行情

选择Snippets选项，选择「发明者量化」子选项中的「获取行情数据」中的「get_bars - 获取各种时间周期的 bar 数据」。
  
![](https://www.fmz.com/upload/asset/168fb8901e050b76861b.png)

自动创建一个单元：

```python
import fmz
fmz.get_bars('btc_usd_bitfinex')
#获取各种时间周期的数据
#fmz.get_bars(symbol, unit='1d', start=None, end=None)
#如MA888或btc_usd_bitfinex
```  

**fmz**包中的```get_bars```函数的声明为：  

```python
def get_bars(symbol, unit='1d', count=200, start=None, end=None):
```
点击运行即可看到输出：  

![](https://www.fmz.com/upload/asset/164f14d2d4687d74577f.png)

## 加载回测环境

选择**Snippets**选项，选择「发明者量化」子选项中的「创建回测」选项。

![](https://www.fmz.com/upload/asset/17499541d77f9f2a10f8.png)

自动创建了一个单元：
```python
from fmz import *
task = VCtx('''backtest
start: 2018-02-19 00:00:00
end: 2018-03-22 12:00:00
period: 15m
exchanges: [{"eid":"OKEX","currency":"LTC_BTC","balance":3,"stocks":0}]
''')
# 创建回测环境
```

接下来就可以执行我们要研究的策略代码了，例如：
```python
account1 = exchange.GetAccount()
# 打印看一下，下单前的账户信息account1
print("account1:", account1)
  
# 下市价单交易
id = exchange.Buy(-1, 0.1)
# 然后打印看下下单函数返回的订单id
print("id:", id)  

account2 = exchange.GetAccount()
# 最后打印看下，订单成交后的账户信息account2（因为是下的市价单，所以一定会成交）
print("account2:", account2)
```

点击「运行按钮」
![](https://www.fmz.com/upload/asset/165e70de16cf1ab7c132.png)

# 本地回测引擎
发明者量化交易平台开源了```JavaScript```语言和```Python```语言的本地回测引擎

- JavaScript语言回测引擎
  
  [项目github地址](https://github.com/fmzquant/backtest_javascript)

  - 安装命令：

    ```
    npm install git+https://github.com/fmzquant/backtest_javascript.git
    ```
  
  - 安装截图：
    
    ![](https://www.fmz.com/upload/asset/167b4a04cdff1b566d75.png)

  - 运行：

    复制```github```项目上的范例代码，粘贴进去即可看到运行结果，运行最后执行```console.log(task.Join())```语句，会输出一个回测结果，是一个JSON数据结构，可以自行解析。

    ![](https://www.fmz.com/upload/asset/17166396e956204407f7.png)

- Python语言回测引擎

  [项目github地址](https://github.com/fmzquant/backtest_python)

  - 安装命令：

    ```
    pip install https://github.com/fmzquant/backtest_python/archive/master.zip
    ```
  
  - 安装截图：

    ![](https://www.fmz.com/upload/asset/1732f65971df399b0480.png)

  - 安装后创建一个```Python```测试策略文件。

    ![](https://www.fmz.com/upload/asset/168b73c9c23db2d47c5c.png)

  - 运行使用：
  
    ![](https://www.fmz.com/upload/asset/16294f0789ea0269241e.png)


# **FMZ平台扩展API**
为了更方便的满足用户各种环境下操作机器人的需要求,FMZ推出平台API调用功能。
  
### 创建ApiKey
![](https://dn-filebox.qbox.me/5625424e96fb259d0648e849823001fa6b9c6e93.png)
    
### API返回码(code)
|描述|代码|
|-|-|
|执行成功|0|
|错误的ApiKey|1|
|错误的签名|2|
|Nonce错误|3|
|方法不正确|4|
|参数不正确|5|
|内部未知错误|6|
    
### 机器人状态
(正常启动)

|状态|代码|
|-|-|
|空闲中|0|
|运行中|1|
|停止中|2|
|已退出|3|
|被停止|4|
|策略有错误|5|

(异常)

|状态|代码|
|-|-|
|策略已过期, 请联系作者重新购买|-1|
|没有找到托管者|-2|
|策略编译错误|-3|
|机器人已经是运行状态|-4|
|余额不足|-5|
|策略并发数超限|-6|

### 简单的例子

Python语言、支持**python2**、**python3**。
**Python范例代码：**
```python
#!/usr/bin/python
# -*- coding: utf-8 -*-
import time
import json
import ssl
ssl._create_default_https_context = ssl._create_unverified_context

try:
    import md5
    import urllib2
    from urllib import urlencode
except:
    import hashlib as md5
    import urllib.request as urllib2
    from urllib.parse import urlencode

accessKey = 'f27bfcXXXXXXXX013c62e98XXXXX817a'
secretKey = 'ffeXXXXXXXX085ff7269XXXXXXXX6f82'

def api(method, *args):
    d = {
        'version': '1.0',
        'access_key': accessKey,
        'method': method,
        'args': json.dumps(list(args)),
        'nonce': int(time.time() * 1000),
        }

    d['sign'] = md5.md5(('%s|%s|%s|%d|%s' % (d['version'], d['method'], d['args'], d['nonce'], secretKey)).encode('utf-8')).hexdigest()
    return json.loads(urllib2.urlopen('https://www.fmz.com/api/v1', urlencode(d).encode('utf-8')).read().decode('utf-8'))
    # 注意： urllib2.urlopen 函数，超时问题，可以设置超时时间
    # urllib2.urlopen('https://www.fmz.com/api/v1', urlencode(d).encode('utf-8'), timeout=10) # 设置超时 10秒

print(api('GetNodeList'))              # 返回托管者列表
print(api('GetPlatformList'))          # 返回交易所列表
print(api('GetRobotList', -1, -1, -1)) # GetRobotList(offset, length, robotStatus int)传-1代表获取全部
print(api('CommandRobot', 123, 'ok'))  # CommandRobot(robotId int64, cmd string)向机器人发送命令
print(api('StopRobot', 123))           # StopRobot(robotId int64)返回机器人状态代码
print(api('RestartRobot', 123))        # RestartRobot(robotId int64)返回机器人状态代码
print(api('GetRobotDetail', 123))      # GetRobotDetail(robotId int64)返回机器人详细信息
```

**Golang范例代码：**
```
package main

import (
    "fmt"
    "time"
    "encoding/json"
    "crypto/md5"
    "encoding/hex"
    "net/http"
    "io/ioutil"
    "strconv"
    "net/url"
)

var apiKey string = ""                                  // 填写自己的FMZ平台api key
var secretKey string = ""                               // 填写自己的FMZ平台secret key
var baseApi string = "https://www.fmz.com/api/v1"

func api(method string, args ... interface{}) (ret interface{}) {
    // 处理args
    jsonStr, err := json.Marshal(args)
    if err != nil {
        panic(err)
    }

    var params map[string]string = map[string]string{
        "version" : "1.0", 
        "access_key" : apiKey,
        "method" : method,
        "args" : string(jsonStr),
        "nonce" : strconv.FormatInt(time.Now().UnixNano() / 1e6, 10),
    }    

    data := fmt.Sprintf("%s|%s|%s|%v|%s", params["version"], params["method"], params["args"], params["nonce"], secretKey)
    h := md5.New()
    h.Write([]byte(data))
    sign := h.Sum(nil)

    params["sign"] = hex.EncodeToString(sign)

    // http request 
    client := &http.Client{}

    // request 
    urlValue := url.Values{}
    for k, v := range params {
        urlValue.Add(k, v)
    }
    urlStr := urlValue.Encode()
    request, err := http.NewRequest("GET", baseApi + "?" + urlStr, nil)
    if err != nil {
        panic(err)
    }    

    resp, err := client.Do(request)
    if err != nil {
        panic(err)
    }

    defer resp.Body.Close()

    b, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        panic(err)
    }

    ret = string(b)

    return 
}

func main() {
    settings := map[string]interface{}{
        "name": "hedge test",
        "strategy": 104150,                      
        "period": 60,                           
        "node" : 73938,                         
        "appid": "member2",                
        "exchanges": []interface{}{
            map[string]interface{}{
                "eid": "Exchange", 
                "label" : "test_bjex", 
                "pair": "BTC_USDT", 
                "meta" : map[string]interface{}{
                    "AccessKey": "",                                // 填写access key
                    "SecretKey": "",                                // 填写secret key
                    "Front" : "http://127.0.0.1:6666/exchange",
                },
            },
        },
    }

    method := "RestartRobot"
    fmt.Println("调用接口：", method)
    ret := api(method, 124577, settings)
    fmt.Println("main ret:", ret)
}
```
    
### 扩展API详解

- FMZ API接口、参数。

  ```https://www.fmz.com/api/v1?```
  
  以上其中``?``符号后跟请求参数。
  
  Python语言描述请求参数：
  ```python
  {
      'version'   : '1.0',
      'access_key': '8a1f6c3785fd78a1848320e0b19js99f',   # access key,在账户管理页面申请
      'method'    : 'GetNodeList',                        # 具体调用的方法
      'args'      : [],                                   # 具体method算法的参数列表
      'nonce'     : 1516292399361,                        # 时间戳，单位毫秒，允许和标准时间时间戳前后误差1小时
                                                          # nonce必须比上一次访问时的nonce数值大
      'sign'      : '085b63456c93hfb243a757366600f9c2'    # 签名
  }
  ```
  
  参数以字符```&```分隔参数名和参数值用符号```=```连接。
  完整的请求URL(method=GetNodeList为例)：
  
  https://www.fmz.com/api/v1?
  access_key=8a1f6c3785fd78a1848320e0b19js99f&
  nonce=1516292399361&
  args=%5B%5D&
  sign=085b63456c93hfb243a757366600f9c2&
  version=1.0&
  method=GetNodeList
  注意请求参数中没有```secret key```。
  
- 签名方式
  
  请求参数中，sign参数是一个加密字符串，加密方法如下：
  按照格式：
  ```
  version + "|" + method + "|" + args + "|" + nonce + "|" + secretKey
  ```
  拼接字符串后
  使用**MD5**加密算法加密字符串，并转换为十六进制数据字符串值。
  该值作为参数sign的值。
  
  签名部分参考代码（Python为例）
  ```python
  # 参数
  d = {
      'version': '1.0',
      'access_key': accessKey,
      'method': method,
      'args': json.dumps(list(args)),
      'nonce': int(time.time() * 1000),
  }
  
  # 计算sign签名（加密）
  d['sign'] = md5.md5(('%s|%s|%s|%d|%s' % (d['version'], d['method'], d['args'], d['nonce'], secretKey)).encode('utf-8')).hexdigest()
  ```
      
#### GetNodeList()
```GetNodeList()```返回托管者列表。

- 参数 args
  无

- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": {
              "nodes": [{
                  "build": "3.3",                 // 版本号
                  "date": "2018-01-19 10:35:24",
                  "id": 34500,
                  "ip": "126.28.21.120",
                  "loaded": 1,                    // 该托管者上运行的机器人数量
                  "name": "iZ9116xhkgtZ",
                  "online": true,                 // 是否在线
                  "os": "linux",                  // 操作系统
                  "wd": 0                         // 是否开启离线报警
              },
              ...
              ]
          },
          "error": null
      }
  }
  ```
    
#### GetPlatformList()
```GetPlatformList()```返回已添加的交易所列表。

- 参数 args
  无

- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": {
              "platforms": [{
                  "eid": "Huobi",
                  "id": 12483,
                  "label": "火币 - 测试ETH/ETC",                            // 添加交易所时的标签
                  "logo": "huobi.png",
                  "name": "火币",
                  "stocks": ["LTC_BTC", "ETH_BTC", "ETC_BTC", "BCH_BTC"],
                  "website": "https://www.huobi.pro/"
              }, {
                  "eid": "AEX",
                  "id": 16345,
                  "label": "AEX",
                  "logo": "",
                  "name": "AEX",
                  "stocks": ["LTC_BTC", "ETH_BTC", "ETC_BTC", "BCC_BTC"],
                  "website": "https://www.aex.com/"
              },
              ...
              ]
          },
          "error": null
      }
  }
  ```
      
#### GetRobotList(...)

```GetRobotList(offset, length, robotStatus, label)```返回机器人列表。

- 参数
  ```offset```为int类型，```length```为int类型，```robotStatus```为int类型，```label```为string类型。
  - offset
  - length
  - robotStatus，传-1代表获取全部。
  - label，自定义标签，可以筛选出这个标签的所有机器人。
  
  范例Python代码，参看以上"4、简单的例子"，以下是Python调用范例：
  ```print api('GetRobotList', 'member2')```把自定义标签为member2的机器人全列出来。
  ```print api('GetRobotList', 0, 5, -1, 'member2')```分页从0到5列出来最多5个标签为member2的机器人。

- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": {
              "all": 53,
              "robots": [{
                  "date": "2017-12-25 09:29:27",
                  "end_time": "2017-12-28 17:44:21",
                  "id": 66054,
                  "is_sandbox": 1,                                      // 值为1则该机器人为模拟盘机器人
                  "name": "C++ 测试策略",
                  "node_guid": "705d9aaaaaaaa93b49baaaaa787581cb087",
                  "profit": 0,
                  "public": 0,
                  "refresh": 151345645647000,
                  "start_time": "2017-12-28 17:44:15",
                  "status": 3,
                  "strategy_id": 65365,
                  "strategy_isowner": true,
                  "strategy_name": "C++  版本  托管者  API  测试策略（数字货币期货、现货市场）",
                  "wd": 0
              }, {
                  "date": "2016-11-25 18:41:03",
                  "end_time": "2017-12-25 14:28:01",
                  "id": 43568,
                  "is_sandbox": 1,
                  "name": "测试东航实盘",
                  "node_guid": "fcd03b2ffffffff12ggggb1e706e",
                  "profit": 0,
                  "public": 0,
                  "refresh": 1514625678000,
                  "start_time": "2017-12-25 14:27:26",
                  "status": 4,
                  "strategy_id": 24738,
                  "strategy_isowner": true,
                  "strategy_name": "测试-CTP商品期货连接状态 (图表显示)",
                  "wd": 0
              },
              ...
              ]
          },
          "error": null
      }
  }
  ```
      
#### CommandRobot(...)

```CommandRobot(RobotId, Cmd)```函数向指定ID的机器人发送命令（由策略中调用的```GetCommand()``` API捕获）。

- 参数
  ```RobotId```为int类型，```Cmd```为string类型，向机器人发送命令。
  
  - RobotId，机器人ID，可以用```GetRobotList(...)```获取。
  - Cmd，该参数是发送给机器人的指令，在机器人策略中的```GetCommand()```函数会捕获到该命令，触发交互（由策略具体实现）。

- 返回值

  ```
  {
      "code": 0,                 // 该次API请求执行成功。
      "data": {
          "result": false,       // 但是，向一个没有运行的机器人发送指令，返回失败。
          "error": null
      }
  }
  ```
      
#### StopRobot(RobotId)

```StopRobot(RobotId)```停止指定ID的机器人。

- 参数
  ```RobotId```为int类型，```RobotId```即机器人ID，可以用```GetRobotList(...)```获取，```StopRobot(RobotId)```函数返回机器人状态代码。
  
- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": 2,           // 2即停止中
          "error": null
      }
  }
  ```
      
#### RestartRobot(...)

```RestartRobot(RobotId, Settings)```重启指定ID的机器人。

- 参数
  - 1、不配置机器人、策略参数```Settings```。
    ```RobotId```，为int类型。
    ```RobotId```，机器人ID可以用```GetRobotList(...)```获取。
  
  - 2、配置机器人、策略参数```Settings```。
    ```RobotId```为int类型，```Settings```为Object类型。
    ```RobotId```，机器人ID可以用```GetRobotList(...)```获取。
    ```Settings```，配置数据对象和创建机器人使用的```Settings```参数格式一致，如下：
    ```
      Settings = {
          "name": "hedge test",
          "args": [["Interval", 500]],            // 策略参数
          "strategy": 25189,                      // 策略ID,可以用GetStrategyList方法获取到
          "period": 60,                           // 周期分钟数
          "node" : 51924,                         // 指定在哪个托管者上运行，不写该属性就是自动分配运行
          "appid": "member2",                     // 自定义字段
          "exchanges": [
              {"pid": 15445, "pair": "ETH_BTC"},     // ZB,pid可以由GetExchangeList方法获取到
              {"pid": 13802, "pair": "BCH_BTC"},     // OKEX,配置了2个交易所对象
              
              // 除了FMZ控制中心配置好的交易所（pid识别），还可以设置没有配置过的交易所配置信息，用来给机器人操作
              {"eid": "OKEX", "pair": "ETH_BTC", "meta" :{"AccessKey": "xxx", "SecretKey": "yyy"}},
              {"eid": "Huobi", "pair": "BCH_BTC", "meta" :{"AccessKey": "xxx", "SecretKey": "yyy"}}
          ]
      }
    ```

    注意：
    eid识别的配置中，```"meta":{"AccessKey": "xxx", "SecretKey": "yyy"}```这些敏感信息（API密钥）。
    FMZ是不储存的，直接转发给托管者程序，所以每次创建或者重启机器人时，必须配置该信息。
    
    如何重启使用插件支持交易所的机器人：
    在配置```Settings```这个参数时，对于```exchanges```属性，可以使用如下设置：
    
    ```
    {"eid": "Exchange", "label" : "testOCX", "pair": "ETH_BTC", "meta" :{"AccessKey": "123", "SecretKey": "1234", "Front" : "http://127.0.0.1:6666/OCX"}}
    ```
  
    "label"属性是给当前通用协议接入的交易所对象设置一个标签，在策略中可以使用```exchange.GetLabel()```函数获取。
  
- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": 1,          // 1即运行中
          "error": null
      }
  }
  ```
      
#### GetRobotDetail(RobotId)

```GetRobotDetail(RobotId)```获取指定ID的机器人详细信息。

- 参数

  ```RobotId```为int类型。
  ```RobotId```，机器人ID可以用```GetRobotList(...)```获取。

- 返回值
  
  ```
  {
      "code": 0,
      "data": {
          "result": {
              "robot": {
                  "charge_time": 1561992608,
                  "charged": 3600,
                  "consumed": 12500000,
                  "date": "2019-07-01 21:50:08",
                  "debug": "{\"Nano\":1561989722431145193,\"Stderr\":\"\",\"Stdout\":\"\"}",
                  "end_time": "2019-07-01 22:02:02",
                  "fixed_id": 85960,
                  "id": 150288,
                  "is_deleted": 0,
                  "is_manager": true,
                  "is_sandbox": 0,
                  "name": "差价监控2",
                  "node_id": 85960,
                  "pexchanges": {
                      "14703": "GateIO",
                      "15445": "ZB",
                      "42960": "OKEX",
                      "44314": "Huobi"
                  },
                  "plabels": {
                      "14703": "Gate.IO(原比特儿)",
                      "15445": "ZB",
                      "42960": "OKEX现货V3测试",
                      "44314": "Huobi - 最新测试"
                  },
                  "profit": 0,
                  "public": 0,
                  "refresh": 1561989724000,
                  "robot_args": "[[\"TickInterval\",500],[\"StrOnePair\",\"spot:Huobi:spot;spot:OKEX:spot;false;60;5;0;0\"],[\"StrTwoPair\",\"spot:ZB:spot;spot:GateIO:spot;false;60;5;0;0\"],[\"StrThreePair\",\"null\"],[\"StrFourPair\",\"null\"],[\"StrSixPair\",\"null\"],[\"StrFivePair\",\"null\"],[\"ResetChart\",false]]",
                  "start_time": "2019-07-01 22:00:54",
                  "status": 4,
                  "strategy_args": "[[\"TickInterval\",\"检测频率(毫秒)\",\"这个是毫秒不要设置的太小了.\",500],[\"StrOnePair\",\"组合1\",\"差价组合\",\"spot:Huobi:spot;spot:OKCoin:spot;false;60;5;0;0\"],[\"StrTwoPair\",\"组合2\",\"差价组合\",\"future:Futures_OKCoin:this_week;spot:OKCoin:spot;false;60;5;0;0\"],[\"StrThreePair\",\"组合3\",\"差价组合\",\"future:Futures_OKCoin:this_week;future:Futures_OKCoin:quarter;true;60;5;0;0\"],[\"StrFourPair\",\"组合4\",\"差价组合\",\"null\"],[\"StrSixPair\",\"组合6\",\"组合\",\"null\"],[\"StrFivePair\",\"组合5\",\"组合\",\"null\"],[\"ResetChart\",\"是否清除上次图表\",\"清除上次图表\",false]]",
                  "strategy_exchange_pairs": "[4,[44314,42960,15445,14703],[\"BTC_USDT\",\"BTC_USDT\",\"ETH_USDT\",\"ETH_USDT\"]]",
                  "strategy_id": 21337,
                  "strategy_last_modified": "2018-11-29 12:07:58",
                  "strategy_name": "数字货币差价监控分析",
                  "summary": "轮询耗时：500ms\n`[{\"type\":\"table\",\"title\":\"pair基础数据\",\"cols\":[\"ID\",\"NameA - NameB\",\"SymbolA - SymbolB\",\"UpdCycle\",\"isUSD\",\"Collect\"],\"rows\":[[\"0 \",\"Huobi/OKEX\",\"spot/spot\",60,false,\"612ms\"],[\"1 \",\"ZB/GateIO\",\"spot/spot\",60,false,\"501ms\"]]},{\"type\":\"table\",\"title\":\"pair行情数据\",\"cols\":[\"ID\",\"NameA - NameB\",\"SymbolA - SymbolB\",\"A_Bids1\",\"B_Asks1\",\"Plus\",\"A_Asks1\",\"B_Bids1\",\"Minus\"],\"rows\":[[\"0 \",\"Huobi/OKEX\",\"spot/spot\",10518.02,10525.1,-7.08,10520,10523,-3],[\"1 \",\"ZB/GateIO\",\"spot/spot\",285.68,286,-0.32,285.8,285.85,-0.05]]},{\"type\":\"table\",\"title\":\"pair统计数据\",\"cols\":[\"ID\",\"NameA - NameB\",\"SymbolA - SymbolB\",\"最大差价\",\"最小差价\",\"正溢价均值\",\"负溢价均值\"],\"rows\":[[\"0 \",\"Huobi/OKEX\",\"spot/spot\",0,-3,0,-1.47],[\"1 \",\"ZB/GateIO\",\"spot/spot\",0.03,-0.05,0.03,-0.05]]}]`\n",
                  "wd": 0
              }
          },
          "error": null
      }
  }
  ```
        
#### GetAccount()

```GetAccount()```返回发明者量化交易平台账户信息。

- 参数

  无

- 返回值
  
  ```
  {
      "code": 0, 
      "data": {
          "result": {
              "username": "littlelittledream",
              "level": 0,
              "consumed": 3235500000,
              "invitation_code": "1545967",
              "points": 25,
              "balance": 6542100000               // 此处的数值是由于精度控制，使用的是整数表示，换算成实际数值需要除以1e8（即：10的8次方），实际此处得出：65.421
          },
          "error": None
      }
  }
  ```
    
#### GetExchangeList()

```GetExchangeList()```返回支持的交易所列表以及需要的配置信息。

- 参数

  无

- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": {
              "exchanges": [{
                  "website": "https://www.huobi.pro/",
                  "name": "火币",
                  "priority": 1,
                  "meta": "[{"desc": "Access Key", "required": true, "type": "string", "name": "AccessKey", "label": "Access Key"}, {"encrypt": true, "name": "SecretKey", "required": true, "label": "Secret Key", "type": "password", "desc": "Secret Key"}]",
                  "eid": "Huobi",
                  "logo": "huobi.png",
                  "id": 1
              }, {
                  "website": "https://www.kex.com/",
                  "name": "KEX",
                  "priority": -99,
                  "meta": "[{"desc": "Access Key", "required": true, "type": "string", "name": "AccessKey", "label": "Access Key"}, {"encrypt": true, "name": "SecretKey", "required": true, "label": "Secret Key", "type": "password", "desc": "Secret Key"}, {"encrypt": true, "required": true, "type": "password", "name": "Password", "label": "交易密码"}]",
                  "eid": "KEX",
                  "logo": "",
                  "id": 43
              }, 
  
               ...
        
              ]
          },
          "error": null
      }
  }
  ```

#### DeleteNode(Nid)

```DeleteNode(Nid)```删除托管者节点。

- 参数

  ```Nid```为int类型，即托管者ID。

- 返回值

  ```
  {
      "code":0,
      "data":{
          "result":true,
          "error":null
      }
  }
  ```
    
#### DeleteRobot(...)

```DeleteRobot(RobotId, DeleteLogs)```删除机器人。

- 参数
  
  ```RobotId```为int类型，```RobotId```要删除的机器人的ID。
  
  ```DeleteLogs```为布尔类型，```DeleteLogs```，设置是否要删除日志，如果传入**true**，即删除日志。

- 返回值 

  ```
  // 机器人删除成功返回值
  {
      "code": 0,
      "data": {
          "result": 0,
          "error": null
      }
  }
  ```
    
#### GetStrategyList()

```GetStrategyList()```获取策略列表。

- 参数

  无

- 返回值

  ```
  {
      "code": 0,
      "data": {
          "result": {
              "strategies": [{
                  "category": 0,
                  "username": "yifidslei",
                  "is_owner": true,
                  "name": "fmz 模拟盘测试策略",
                  "language": 0,
                  "hasToken": false,
                  "args": "[]",
                  "is_buy": false,
                  "public": 0,
                  "last_modified": "2018-01-18 12:36:03",
                  "date": "2018-01-17 09:19:32",
                  "forked": 0,
                  "id": 63372
              }, {
                  "category": 20,
                  "username": "bifndslez",
                  "is_owner": true,
                  "name": "画线类库",
                  "language": 0,
                  "hasToken": false,
                  "args": "[]",
                  "is_buy": false,
                  "public": 0,
                  "last_modified": "2017-05-08 09:44:18",
                  "date": "2017-04-19 10:38:14",
                  "forked": 0,
                  "id": 39677
              },
              
              ...
              ],
              "all": 20
          },
          "error": null
      }
  }
  ```

#### NewRobot(Settings)

```NewRobot(Settings)```根据参数设置创建一个新的机器人。

- 参数

  ```Settings```为Object类型。
  ```Settings```是一个机器人配置对象，描述解释如下：
  ```Settings```对象各属性描述：
  
  ```
  Settings = {
      "name": "hedge test",
      "args": [["Interval", 500], ["MAType", 0, 75882]],            // 策略参数,不一定要和策略参数顺序一致，不过参数名必须一致
                                                                    // 注意：参数数组中第二个元素["MAType", 0, 75882]是一个包含三个元素的数组
                                                                    // 其中第一个元素MAType是该机器人绑定策略引用的模板上的参数
                                                                    // 第二个元素0是参数MAType的设置的具体值
                                                                    // 第三个元素75882是MAType这个参数所属模板的ID，用来标识确定这个参数是哪个模板的参数
      "strategy": 25189,                      // 策略ID,可以用GetStrategyList方法获取到
      "period": 60,                           // 周期分钟数
      "node" : 52924,                         // 可以指定在哪个托管者上运行，不写该属性就是自动分配
      "appid": "member2",                     // 自定义字段
      "exchanges": [
          {"pid": 15445, "pair": "ETH_BTC"},     // ZB,pid可以由GetExchangeList方法获取到
          {"pid": 13802, "pair": "BCH_BTC"},     // OKEX
                                                 // 除了FMZ控制中心配置好的交易所（pid识别），还可以设置没有配置过的交易所配置信息，用来给机器人操作
          {"eid": "OKEX", "pair": "ETH_BTC", "meta" :{"AccessKey": "xxx", "SecretKey": "yyy"}},
          {"eid": "Huobi", "pair": "BCH_BTC", "meta" :{"AccessKey": "xxx", "SecretKey": "yyy"}}
      ]
  }
  ```
  
  注意：
  eid识别的配置中，```"meta":{"AccessKey": "xxx", "SecretKey": "yyy"}```这些敏感信息（API密钥）。
  FMZ是不储存的，直接转发给托管者程序，所以每次创建或者重启机器人时，必须配置该信息。
  
  如何创建使用插件支持交易所的机器人：
  在配置```Settings```这个参数时，对于```exchanges```属性，可以使用如下设置：
  
  ```
  {"eid": "Exchange", "label" : "testOCX", "pair": "ETH_BTC", "meta" :{"AccessKey": "123", "SecretKey": "1234", "Front" : "http://127.0.0.1:6666/OCX"}}
  ```
  
  "label"属性是给当前通用协议接入的交易所对象设置一个标签，在策略中可以使用```exchange.GetLabel()```函数获取。
  
- 测试用策略：

  - 策略参数：

    ```Interval```

  - 策略代码
    JavaScript范例：
    ```javascript
    function main(){
        Log(exchange.GetAccount())
        Log(exchange.GetTicker())
        Log(exchange.GetDepth())
        Log("Interval:", Interval)
    }
    ```

- 返回值：

  ```
  // 成功创建 机器人
  {
      "code": 0,
      "data": {
          "result": 74260,
          "error": null
      }
  }
  ```

  实盘机器人创建并运行

  ![](https://dn-filebox.qbox.me/9e3757aa6bf27a42c144a27d850207e920a6da3b.png)
        
#### PluginRun(Settings)

```PluginRun(Settings)```使用扩展API调用**调试工具**。

![](https://dn-filebox.qbox.me/47b701397addaaa086af6556b6b88578192b128b.png)

- 参数

  ```Settings```为Object类型，调试工具中的设置（settings配置中包括了测试代码code）。

- 测试代码

  Python范例：
  ```python
  #!/usr/bin/python
  # -*- coding: utf-8 -*-
  import time
  import md5
  import urllib
  import json
  
  accessKey = 'f77XXXXXXXXXXXXXXX757'              # API KEY已经打码，可用自己的API KEY测试
  secretKey = 'd8XXXXXXXXXXXXXXXX41ca97ea15'       # API KEY已经打码，可用自己的API KEY测试
  
  def api(method, *args):
      d = {
          'version': '1.0',
          'access_key': accessKey,
          'method': method,
          'args': json.dumps(list(args)),
          'nonce': int(time.time() * 1000),
          }
      d['sign'] = md5.md5('%s|%s|%s|%d|%s' % (d['version'], d['method'], d['args'], d['nonce'], secretKey)).hexdigest()
      return json.loads(urllib.urlopen('https://www.fmz.com/api/v1', urllib.urlencode(d)).read())
  
  code = '''
  function main() {
      Log(exchange.GetTicker())
      exchange.SetTimeout(2000);
      return exchanges[0].GetTicker()
  }
  '''
  
  settings = { 
      "period": 60, 
      "source": code, 
      "node" : 54913,                               # 托管者ID，可以指定在哪个托管者上运行机器人，如果该值为-1，代表自动分配。
      "exchanges": [
          {"eid": "OKEX", "pair": "ETH_BTC", "meta" :{"AccessKey": "123abc", "SecretKey": "123abc"}},
          {"eid": "Huobi", "pair": "BCH_BTC", "meta" :{"AccessKey": "123abc", "SecretKey": "123abc"}}
      ]
  }

  print api("PluginRun", settings)
  ```

  ```{"eid": "OKEX", "pair": "ETH_BTC", "meta" :{"AccessKey": "123abc", "SecretKey": "123abc"}}```
  ```{"eid": "Huobi", "pair": "BCH_BTC", "meta" :{"AccessKey": "123abc", "SecretKey": "123abc"}}```
  注意**settings**在调试工具中只用设置一个（在调试工具页面使用时也只支持添加一个）
  在**settings**里设置2个交易所对象不会引起报错，但是在代码中如果访问第二个交易所对象就会报错误。

- 返回值

  api("PluginRun", settings) 返回结果
  ```
  {
      u'code': 0, 
      u'data': {
          u'result': u'{"logs":[{"PlatformId":"","OrderId":"0","LogType":5,"Price":0,"Amount":0,"Extra":"{\\"Info\\":{\\"date\\":\\"1523715057\\",\\"ticker\\":{\\"high\\":\\"0.06400845\\",\\"vol\\":\\"117648.31546800\\",\\"last\\":\\"0.06204514\\",\\"low\\":\\"0.06178666\\",\\"buy\\":\\"0.06200001\\",\\"sell\\":\\"0.06208728\\"}},\\"High\\":0.06400845,\\"Low\\":0.06178666,\\"Sell\\":0.06208728,\\"Buy\\":0.06200001,\\"Last\\":0.06204514,\\"Volume\\":117648.315468,\\"OpenInterest\\":0,\\"Time\\":1523715057726}","Instrument":"","Direction":"","Time":1523715057726}],"result":"{\\"Info\\":{\\"date\\":\\"1523715057\\",\\"ticker\\":{\\"vol\\":\\"117648.31546800\\",\\"last\\":\\"0.06204514\\",\\"low\\":\\"0.06178666\\",\\"buy\\":\\"0.06200001\\",\\"sell\\":\\"0.06208728\\",\\"high\\":\\"0.06400845\\"}},\\"High\\":0.06400845,\\"Low\\":0.06178666,\\"Sell\\":0.06208728,\\"Buy\\":0.06200001,\\"Last\\":0.06204514,\\"Volume\\":117648.315468,\\"OpenInterest\\":0,\\"Time\\":1523715057774}"}\n', 
          u'error': None
      }
  }
  ```
    
#### GetRobotLogs(...)

```GetRobotLogs(robotId, logMinId, logMaxId, logOffset, logLimit, profitMinId, profitMaxId, profitOffset, profitLimit, chartMinId, chartMaxId, chartOffset, chartLimit, chartUpdateBaseId, chartUpdateDate)```获取指定ID机器人的日志信息。

- 参数

  |参数名|类型|备注|
  |-|-|-|
  |robotId|为int类型|机器人ID|
  
  **table Log**，查询数据库表Log的数据：

  |参数名|类型|备注|
  |-|-|-|
  |logMinId|为int类型|Log日志的最小ID|
  |logMaxId|为int类型|Log日志的最大ID|
  |logOffset|为int类型|由logMinId和logMaxId确定范围后，根据logOffset偏移（跳过多少条记录），开始作为获取数据的起始位置。|
  |logLimit|为int类型|确定起始位置后，选取的数据记录条数。|
   
  **table Profit**，查询数据库表Profit的数据：

  |参数名|类型|备注|
  |-|-|-|      
  |profitMinId|为int类型|记录最小ID|
  |profitMaxId|为int类型|记录最大ID|
  |profitOffset|为int类型|偏移（跳过多少条记录），作为起始位置|
  |profitLimit|为int类型|确定起始位置后，选取的数据记录条数。|
  
  **table Chart**，查询数据表Chart的数据：

  |参数名|类型|备注|
  |-|-|-|      
  |chartMinId|为int类型|记录的最小ID|
  |chartMaxId|为int类型|记录的最大ID|
  |chartOffset|为int类型|偏移|
  |chartLimit|为int类型|需要获取的记录条数|
  |chartUpdateBaseId|为int类型|查询的更新后的基础ID|
  |chartUpdateDate|为int类型|数据记录更新时间戳，会筛选出比这个时间戳大的记录|
  
  Python范例：
  ```python
  api('GetRobotLogs', 63024, 0, 0, 7, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)    # 具体代码，参看以上内容：4、简单的例子，此处不再赘述，只写GetRobotLogs的调用和参数传入。
  ```

- 返回值
  返回数据：

  ```
  {
      "code": 0,
      "data": {
          "result": {
              "status": 1,
              "updateTime": 1527049990197,
              "wd": 0,
              "logs": [{
                  "Max": 3984,
                  "Arr": [
                      [3977, 3, "Futures_OKCoin", "", 0, 0, "Sell(688.9, 2): 20016", 1526954372591, "", ""],
                      [3976, 5, "", "", 0, 0, "OKCoin:this_week 仓位过多, 多: 2", 1526954372410, "", ""]
                  ],
                  "Total": 1503,
                  "Min": 2482
              }, {
                  "Max": 0,
                  "Arr": [],
                  "Total": 0,
                  "Min": 0
              }, {
                  "Max": 0,
                  "Arr": [],
                  "Total": 0,
                  "Min": 0
              }],
              "chart": "",
              "refresh": 1527049988000,
              "summary": "...", 
              "chartTime ": 0, 
              "node_id ": 50755, 
              "online ": true
          }, 
          "error ": null
      }
  }
  ```

  查询的日志截图：
  ![](https://dn-filebox.qbox.me/58aa7b866e2148eefca4e566cc8ef1a166c924a1.png)

  以上返回结果数据中Arr属性值描述：

  ```
  "Arr": [
      [3977, 3, "Futures_OKCoin", "", 0, 0, "Sell(688.9, 2): 20016", 1526954372591, "", ""],
      [3976, 5, "", "", 0, 0, "OKCoin:this_week 仓位过多, 多: 2", 1526954372410, "", ""]
  ],
  ```

  |id|logType|eid|orderId|price|amount|extra|date|contractType|direction|
  |-|-|-|-|-|-|-|-|-|-|
  |3977|3|"Futures_OKCoin"|""|0|0|"Sell(688.9, 2): 20016"|1526954372591|""|""|
  |3976|5|""|""|0|0|"OKCoin:this_week 仓位过多, 多: 2"|1526954372410|""|""|

- ```extra```为打印日志，附加消息。

- ```logType```值具体代表的日志类型：
  
  |logType:|0|1|2|3|4|5|6|
  |-|-|-|-|-|-|-|-|
  |logType意义:|BUY|SALE|RETRACT|ERROR|PROFIT|MESSAGE|RESTART|
  |中文意义|买单类型日志|卖单类型日志|撤销|错误|收益|日志|重启|

# **其它**
### 自定义数据源 DataSource

系统用GET方法请求自定义的URL(可公开可访问的网址)来获取外部数据源进行回测, 附加的请求参数如下:

| 参数 | 意义 | 说明 |
| ------ | ------ | ------ |
| symbol | 品种名 | 如: BTC_USD_OKCoin_EN |
| eid | 交易所 | 如: OKCoin_EN |
| round | 价格精度 | 如3 那么返回的数据里的价格都要乘于1000取整 |
| vround | 数量精度 | 如2 那么返回的数据里的数量都要乘于100取整 |
| period | bar周期(毫秒) | 比如60000为请求分钟bar |
| depth | 深度档数 | 1-20 |
| trades | 是否需要分笔数据 | true/false |
| from | 开始时间 | unix时间戳 |
| to | 结束时间 | unix时间戳 |

注:

```text
round与vround是为了避免网络传输过程中浮点数的精度丢失设计的两个参数, 数字都采用整形传输。
```

一个拼接后的数据的例子: 
```text
http://customserver:80/data?symbol=BTC_USD_OKCoin_EN&eid=OKCoin_EN&round=3&vround=3&period=900000&from=1564315200&to=1567267200
```

返回的格式必须为以下两种格式(可返回任意两种格式, 系统自动识别):

> 普通的Bar级回测
```javascript
{
    "schema":["time","open","high","low","close","vol"],
    "data":[[1564315200000,9531300,9531300,9497060,9497060,787],[1564316100000,9495160,9495160,9474260,9489460,338]]
}
```

> Tick级回测的数据(包含盘口深度信息, 深度格式为[价格,量]的数组, 可有多级深度, asks为价格升序, bids为价格倒序)
```javascript
{
    "schema":["time","asks", "bids","trades","close","vol"],
    "data":[[1564315200000,[[9531300,10]], [[9531300,10]],[[1564315200000,0,9531300,10]],9497060,787]]
}
```

**说明**

| 字段 | 说明 |
| ------ | ------ |
| schema | 指定data数组里列的属性,区分大小写, 仅限于 time,open,high,low,close,vol,asks,bids |
| data | 一个按schema指一列保存数据的数组 |
| detail | 商品期货的品种需要提供的属性 |

**detail字段**

| 字段 | 说明 | 例子 |
| ------ | ------ | ------ |
| PriceTick | 一跳的值 | 0.1 |
| VolumeMultiple | 一手多少个单位 | 100 |
| ExchangeID | 交易所ID | CZCE |
| LongMarginRatio | 做多保证金比率 | 0.2 |
| ShortMarginRatio | 做空保证金比率 | 0.2 |
| InstrumentID | 合约真实代码 | rb1906 |

**数据格式**

| 字段 | 说明 |
| ------ | ------ |
| asks/bids | [[价格,数量],...] |
| trades | [[时间,方向(0:买,1:卖),价格,数量],...]|

**自定义数据源范例：**

指定数据源，网址：```http://xxx.xx.x.xx:9090/data```
自定义数据服务端，使用golang编写：

```
package main 
import (
    "fmt"
    "net/http"
    "encoding/json"
)


func Handle (w http.ResponseWriter, r *http.Request) {
    // e.g. set on backtest DataSourse: http://xxx.xx.x.xx:9090/data

    // r.URL: /data?depth=20&detail=true&eid=Binance&from=1566820800&period=900000&round=3&symbol=BTC_USDT_Binance&to=1569686400&trades=1&vround=5
    
    // response
    defer func() {
        // response data

        /* e.g. data
        {
            "schema":["time","open","high","low","close","vol"],
            "data":[
                [1564315200000,9531300,9531300,9497060,9497060,787],
                [1564316100000,9495160,9495160,9474260,9489460,338]
            ]
        }
        */

        ret := map[string]interface{}{
            "schema" : []string{"time","open","high","low","close","vol"},
            "data" : []interface{}{
                []int64{1564315200000,9531300,9531300,9497060,9497060,787},
                []int64{1564316100000,9495160,9495160,9474260,9489460,338},
            },
        }

        b, _ := json.Marshal(ret)
        w.Write(b)
    }()
}


func main () {
    fmt.Println("listen http://localhost:9090")
    http.HandleFunc("/data", Handle)
    http.ListenAndServe(":9090", nil)
}
```

测试策略，JavaScript范例：
```
/*backtest
start: 2019-07-28 00:00:00
end: 2019-07-29 00:00:00
period: 1m
exchanges: [{"eid":"OKEX","currency":"BTC_USDT","feeder":"http://120.24.2.20:9090/data"}]
*/

function main() {
    var ticker = exchange.GetTicker()
    var records = exchange.GetRecords()
    Log(ticker)
    Log(records)
}
```

![](https://www.fmz.com/upload/asset/164b03dc5e6ccc00848c.png)

回测系统中自定义的数据画出的图表：
![](https://www.fmz.com/upload/asset/1669174fd58055c61f96.png)
策略打印信息：
![](https://www.fmz.com/upload/asset/16673deae7c3a18a5c6e.png)
  
### Websocket协议
**数字货币```WebSocket```协议**

|交易所|备注|
|-|-|
|OKEX V1|支持WebSocket协议后，就无法使用代码exchange.IO("currency", "ETH")切换币种功能（切换为 以太币）|
|火币|支持WebSocket协议后，就无法使用代码exchange.IO("currency", "ETH")切换币种功能|
    
### 交易所杠杆账户模式
**切换为杠杠账户模式**

使用```exchange.IO("trade_margin")```切换为杠杠账户模式，下单、获取账户资产将访问交易所杠杆接口。
使用```exchange.IO("trade_normal")```切换回普通账户模式。

支持的交易所：

|交易所|备注|
|-|-|
|OKEX V3|杠杆账户模式的交易对和普通的有所不同，有些交易对可能没有。|
|火币|杠杆账户模式的交易对和普通的有所不同，有些交易对可能没有。火币杠杆账户有全仓和逐仓之分，使用```trade_margin```切换为杠杆账户逐仓，使用```trade_super_margin```切换为杠杆账户全仓。|
|ZB|资金为QC才可转入，杠杆交易板块，不同交易对之间资金独立，即在ETH_QC交易对下的QC币数，在BTC_QC中看不到|
|FCoin|--|
|币安（Binance）|--|
    
### 托管者已经定义的功能函数
  
#### 1、```onexit()```扫尾函数

处理扫尾工作，最长执行5分钟，由用户实现。

JavaScript范例：
```javascript
function main(){
    Log("开始运行, 5秒后 停止，并执行扫尾函数！")
    Sleep(1000 * 5)
}

// 扫尾函数实现
function onexit(){
    var beginTime = new Date().getTime()
    while(true){
        var nowTime = new Date().getTime()
        Log("程序停止倒计时..扫尾开始，已经过去：", (nowTime - beginTime) / 1000, "秒！")
        Sleep(1000)
    }
}
```
![](https://dn-filebox.qbox.me/2f1197141de79b13701857a4eb897602f298ba43.png)
  
#### 2、```init()```初始化函数
  
用户实现初始化函数```init()```，会在策略开始时自动执行```init()```函数，完成初始化任务。

JavaScript范例：
```javascript
function main(){
    Log("程序第一行代码执行！", "#FF0000")
    Log("退出！")
}

function init(){     // 初始化函数
    Log("初始化！")
}
```

![](https://dn-filebox.qbox.me/60317252def9ef74f612e176528d20d4dcdb1fe7.png)

#### 3、```onerror()```函数

发生异常时，会触发```onerror()```函数执行。
该函数不支持**Python**策略。

