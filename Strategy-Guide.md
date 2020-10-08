---
description: Best practices for testing any trading strategy on Tradingivew.com
---

# Strategy Testing

## Strategy Testing

_Guidelines and best practices when testing a strategy on_ [_Tradingview_](https://marketgodx.com/tradingview)_.com_

This portion examines the [tradingview](https://marketgodx.com/tradingview) trading platform and the strategy testing engine that enables users to test the historical success and potential revenue generated over a strategy's lifetime. The MarketGod Indicator includes a strategy backtest which users can use in tandem or independently of the Indicator.

1. General differences between the Strategy and Study functions on [Tradingview](https://marketgodx.com/tradingview)
2. How to set the given settings of a strategy to receive the most accurate results
3. How to to interpret the results seen when backtesting a [Tradingview](https://marketgodx.com/tradingview) strategy

[Tradingview](https://marketgodx.com/tradingview).com is an online charting platform that offers a powerful solution and test trading engine for users looking to build any trading approach of their own. Tradingview users have the ability to define, develop and refine their own strategies and they can be applied to all general strategies on [tradingview](https://marketgodx.com/tradingview).com and the comprehensive results are illustrative of the success one sees from a given trading approach.

### **Studies Vs Strategies On Tradingview**

{% embed url="https://www.youtube.com/watch?v=eAaaiRVEcyw&t=4s" caption="Here we evaluate and differentiate the differences between strategies and studies on tradingview.com" %}

[Tradingview](https://marketgodx.com/tradingview) differentiates strategies from studies in multiple ways that will be discussed below. If unfamiliar with the topic, know that Studies and Indicators are the same thing. Any Oscillator, Chart overlay, indicator, etc is a STUDY in technicality. Studies differ directly in that strategies are reactive to market environment and variables change given the situation, while studies will be more of a 'rinse, repeat' kind of set-up in which we can generate alerts from in which we use to apply a strategy to.

In essence, indicators are used to READ a market, while strategies are used to PLAY the market.

Indicators can not place orders or cannot be modified to fit a given environment. They will always give the same result at the same time with the same

[Tradingview's](https://marketgodx.com/tradingview) native programming language Pine script, enables traders to develop algorithms they can apply as both indicators and strategies. Some users are unaware that indicators are completely unique from strategies and do not imply a given result from a reading or measurement taken. In their own functionality the call for an indicator over a strategy actually leads to almost a different process entirely for defining the price movement and what the intended result is. For one, indicators can establish alerts to be set that the trader will follow and receive on their mobile device when triggered. Strategies however, are limited in this ability and cannot fire alerts.

The challenge is that of the [Tradingview](https://marketgodx.com/tradingview) users testing their strategies do not know how to interpret the results provided by Tradingview, which we aim to accomplish by showing specific examples and methods of testing, a standard of practice for our users and all Tradingview users to follow, along with various resources for reading further into this subject.

Some of the examples below are directly from the [Tradingview](https://marketgodx.com/tradingview) blog, and resources provided by the PineCoders Community \(Tradingview endorsed group & pine script MOD’s\). These items will be cited formally and linked.

The strategy report makes interpreting the success of a strategy relatively easy with its first look as we see above. The initial reporting metrics appear and logically make sense as well. But once we pivot over to the list of trades, [Tradingview has identified 4 components that are specified in this blog post](https://www.tradingview.com/blog/en/changes-in-the-backtesting-report-16416/)

![](../../.gitbook/assets/12.png)

### Strategy Settings and Associated Terms

<table>
  <thead>
    <tr>
      <th style="text-align:left">Terms</th>
      <th style="text-align:left">Definitions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align:left"><b>Profit (1)(from image)</b>
      </td>
      <td style="text-align:left">
        <p>This shows the profit per trade and the percentage gain or loss of that
          trade.</p>
        <p>&lt;b&gt;&lt;/b&gt;</p>
      </td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Cumulative Profit (2)(from Image)</b>
      </td>
      <td style="text-align:left">
        <p>This shows the total profits or losses of the strategy after closing a
          trade and the percentage gain or loss of the strategy over time.</p>
        <p>&lt;b&gt;&lt;/b&gt;</p>
      </td>
    </tr>
    <tr>
      <td style="text-align:left">
        <p><b>Run-up (3)(from Image)</b>
        </p>
        <p></p>
      </td>
      <td style="text-align:left">
        <p>This shows the maximum possible profit of the trade according to the strategy
          as well as the maximum percentage gain.</p>
        <p>&lt;b&gt;&lt;/b&gt;</p>
      </td>
    </tr>
    <tr>
      <td style="text-align:left">
        <p><b>Draw down (4) (from Image)</b>
        </p>
        <p></p>
      </td>
      <td style="text-align:left">
        <p>This shows the maximum possible loss of the trade according to the strategy
          as well as the maximum percentage loss.</p>
        <p>Definitions for Terms Used Across <a href="https://marketgodx.com/tradingview">Tradingview</a> Settings
          and Reporting Strategies</p>
        <p>It is important to be familiar with the terminology of the various settings
          and customization to parameters the trader has direct ability to change
          when back-testing. Many of these settings exponentially impact the result
          of th</p>
      </td>
    </tr>
  </tbody>
</table>

**Slippage**

Slippage refers to the conflict between the expected price of a deal and the price at which the trade is executed. Slippage can occur at any time but is most prevalent during periods of volatility when market orders are used. It can also occur when a large order is executed

but there isn't enough volume at the chosen price to maintain the current dictation /ask spread.

**Pyramiding**

Pyramiding involves adding to profitable views to take reward of an instrument that is performing well. It allows for large profits to be made as the status grows. Best of all, it does not have to increase jeopardy if performed properly.

### **Recommended Candle Type For Back Tests**

Normal Candlesticks \(OHLC\) are the only input we recommend using for back-testing any Tradingview strategy.

Non-standard chart types can provide traders with alternative ways of interpreting price action, but they are not designed to test strategies or run automated traded systems where results depend on the ability to enter and exit trades at precise price levels at specific times, whether orders are issued manually or arithmetically. Ironically, the same characteristics that make non-standard chart types interesting from an analytical point of view also make them ill-suited to trade execution. Why? Because of the dislocation that a synthetic view of price action creates between its non-standard chart prices and real market prices at any given point in time. Switching from a non-standard chart price point into the market always entails a translation of time/price dimensions that results in uncertainty—and uncertainty concerning the level or the time at which orders are executed is detrimental to all strategies.

[Read why on this published post from PineCoders](https://marketgodx.com/why-backtest-with-candles)

Generally, these are pretty straightforward terms that are returned by the Trading View engine but you need to be able to understand what is going on with the numbers in it to understand how your orders succeeded in your given Trading approach and strategy. Below is an included glossary to reference the different meetings associated with each term when running your strategy and how you can use them to evaluate the performance.

### **Measuring The Performance Of Any Strategy**

Understanding the definitions of these terms will ultimately add to your general understanding of your strategies performance performance

As you may know by now, back-testing a strategy is a key component in solidifying the base to your overall strategy, which makes the interpreting of its performance report all that more important.

The Strategy Performance Reports appear on the bottom of your [Tradingview](https://marketgodx.com/tradingview) charts in the management panel, with the tab location next to the Pine Script Terminal. The report itself contains

1. The Strategy Performance Overview
2. An in-depth Strategy Performance Summary
3. A List of Trades that were entered and traded

Many of these performance details are self explanatory, That said, one of the reasons we wanted to write this guide. was because there are a few generalizations and inaccurate assumptions made about the meaning of a few performance details to clear up. These are items to consider when interpreting them on a case by case basis. Below, we touch on the terms referenced and how they could be accurately interpreted on a general level.

## Strategy Testing Results - By Page 

### The Overview Page

![The Strategy Testing &apos;Overview&apos; Page appears when running a test strategy on Tradingview.com](../../.gitbook/assets/13.png)

<table>
  <thead>
    <tr>
      <th style="text-align:center"><b># </b>
      </th>
      <th style="text-align:left"><b>Term </b>
      </th>
      <th style="text-align:left">Definition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align:center">1</td>
      <td style="text-align:left"><b>Net Profit </b> 
      </td>
      <td style="text-align:left">The total percent gained in a strategy. You want this to be as high as
        possible. Measured after fees</td>
    </tr>
    <tr>
      <td style="text-align:center">2</td>
      <td style="text-align:left"><b>Number of Trades Entered </b>
      </td>
      <td style="text-align:left">Variable on your time frame traded and the frequency of trading. An adequate
        sample size in statistical textbooks would say aim for 30 or more for the
        period you are testing. Ultimately, the frequency is your preference on
        its result.</td>
    </tr>
    <tr>
      <td style="text-align:center">3</td>
      <td style="text-align:left"><b>Percent Profitable </b>
      </td>
      <td style="text-align:left">Note, this is NOT how good or bad your strategy is. While ideally you
        want 40%+ win rate, there are cases in which you can win 80% of your trades
        but still lose money overall on the total return. The difference is in
        the scale and size of the wins and losses. if the weight of the losses
        is substantial enough, you can easily be in the red, despite winning the
        majority of your trades.</td>
    </tr>
    <tr>
      <td style="text-align:center">4</td>
      <td style="text-align:left"><b>Profit Factor </b>
      </td>
      <td style="text-align:left">The profit factor is a simple ratio between the Gross Profit and Gross
        Loss values.</td>
    </tr>
    <tr>
      <td style="text-align:center">5</td>
      <td style="text-align:left"><b>Max Draw Down</b>
      </td>
      <td style="text-align:left">A draw-down is the peak-to-trough decline during a specific recorded period
        of an investment, fund or commodity security. a draw-down is usually quoted
        as the percentage between the peak and the subsequent trough.</td>
    </tr>
    <tr>
      <td style="text-align:center">6</td>
      <td style="text-align:left"><b>Average Trade Size</b>
      </td>
      <td style="text-align:left">
        <p>Averaged out value of each confirmed trade</p>
        <p>&lt;b&gt;&lt;/b&gt;</p>
      </td>
    </tr>
    <tr>
      <td style="text-align:center">7</td>
      <td style="text-align:left"><b>Length of Bars</b>
      </td>
      <td style="text-align:left">Length of average trade for given period</td>
    </tr>
  </tbody>
</table>

### The Performance Summary

![](../../.gitbook/assets/14.png)

**Once you have run your backtesting strategy you will see a screen similar to this above the screen showing the results from the strategy approach. Shown here is the Performance Summary found on tab \#2 of the report.**

## Strategy Specific Terms

Terms found on the 'Performance Summary' Page \(middle page\) on the Strategy Test results

<table>
  <thead>
    <tr>
      <th style="text-align:left">Term</th>
      <th style="text-align:left">Definition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align:left"><b>Net Profit </b>
      </td>
      <td style="text-align:left">Profit after Fees</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Gross Profit</b>
      </td>
      <td style="text-align:left">Profit after fees</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Gross Loss</b>
      </td>
      <td style="text-align:left">Total sum of all losing trades</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Max Draw Down</b>
      </td>
      <td style="text-align:left">
        <p>A drawdown is the peak-to-trough decline during a specific recorded period
          of an investment, fund or commodity security. a drawdown is usually quoted
          as the percentage between the peak and the subsequent trough.</p>
        <p></p>
      </td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Buy &amp; Hold Return</b>
      </td>
      <td style="text-align:left">Buy and hold return is a very useful benchmark to help you decide if all
        your effort is really worth it. It measures what your PNL would be if you
        just bought an asset and held it until the end of the test. If you cannot
        beat the buy and hold return then deploying an active trading strategy
        makes no sense. Of course, as with anything, there are some caveats to
        this. The first is that if your strategy spends very little time in the
        market, you might see the reduced risk of getting caught in a large downturn
        as a benefit. Additionally, depending on the length of your test, you may
        choose to ignore the buy and hold returns as it may not represent a clear
        comparison of the performance through different market regimes/cycles.</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Sharpe Ratio</b>
      </td>
      <td style="text-align:left">Sharpe Ratio refers to the proportional return you receive for holding
        a level of risk over a specific period of time.</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Profit Factor</b>
      </td>
      <td style="text-align:left">The profit factor is a simple ratio between the Gross Profit and Gross
        Loss values.</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Max Contracts Held</b>
      </td>
      <td style="text-align:left">Max positions open at one time self explanatory. Variable on pyramids
        as well</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Open PL</b>
      </td>
      <td style="text-align:left">If you still have an open position at the end of your backtest, the current
        PnL for that position will be listed here.</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Commission Paid</b>
      </td>
      <td style="text-align:left">Self explanatory This is a sum of all the commissions paid.</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Total Closed Trades</b>
      </td>
      <td style="text-align:left">How Many Trades have closed</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Total Open Trades</b>
      </td>
      <td style="text-align:left">If the trader is still in a position at time of report</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Number Winning Trades</b>
      </td>
      <td style="text-align:left">How many trades were won</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Number Losing Trades</b>
      </td>
      <td style="text-align:left">How many trades were not won</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Percent Profitable</b>
      </td>
      <td style="text-align:left">Of the trades entered, what percent of them were profitable?</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Avg Trade</b>
      </td>
      <td style="text-align:left">Average Trade value, regardless of result</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Avg Win Trade</b>
      </td>
      <td style="text-align:left">Average size of the trades won</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Avg Lost Trade</b>
      </td>
      <td style="text-align:left">Avg size of trades lost</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Ratio Avg Win / Avg Loss</b>
      </td>
      <td style="text-align:left">Provides the ratio of the gross loss / gross win value</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Largest Losing Trade</b>
      </td>
      <td style="text-align:left">Biggest lost in one trade / position</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Largest Win Trade</b>
      </td>
      <td style="text-align:left">Biggest gain in one trade / position</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Avg # Bars In Trades</b>
      </td>
      <td style="text-align:left">Average length of trade position</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Avg # Bars In Winning Trades</b>
      </td>
      <td style="text-align:left">Average length of winning trades</td>
    </tr>
    <tr>
      <td style="text-align:left"><b>Avg # Bars In Losing Trades</b>
      </td>
      <td style="text-align:left">
        <p>Average length of losing trades</p>
        <p></p>
      </td>
    </tr>
  </tbody>
</table>

![](../../.gitbook/assets/16.jpeg)

In conclusion, the final tips we have for trading are listed below. This guide will ideally be added to over time so remember to check back from time to time in the event any items have changed.

## Best Practices for Strategy Testing on Tradingview

1. Use OHLC \(normal\) candles
2.  Always make sure the 'recalculate on every tick' is UNCHECKED in the settings panel
3. Set slippage to reflect the fees you experience per trade
4. Remember that a high percentage of trade profitability DOES NOT ensure the strategy is solid. A strategy with 30% win-rate can yield higher return than one with 70%+. At the end of the day, the ONLY THING THAT MATTERS IS YOUR TAKE HOME PROFIT.

### Further Reading into Strategies

* [Further Reading on Max Drawdown](https://www.investopedia.com/terms/d/drawdown.asp) 
* [Back Test Rookies Tradingview: Strategy Tester – Performance Summary](https://backtest-rookies.com/2018/07/06/tradingview-strategy-tester-performance-summary/) 
* [Pinecoders Script Post Why use OHLC with back testing?](https://marketgodx.com/repainting-when-not-using-security)
* [Tradingview Pine Reference Manual](https://www.tradingview.com/pine-script-reference/)
* [Pine Version 4 Manual](https://www.tradingview.com/pine-script-docs/en/v4/Introduction.html)
* [PineCoder's Testing Engine](https://www.tradingview.com/script/dYqL95JB-Backtesting-Trading-Engine-PineCoders/) \(highly recommended\)

_**Please be sure to**_ [_**review our legal policies and disclaimers**_](https://marketgod.io/legal) _**before trading any financial securities with any content put forth by our team and organization**_

## Automation

**Plus Other External Tools**

Automation for our tool has always been the goal. In 2020 we are launching an offering through [Trendspider](https://www.marketgodx.com/trendspider), which will enable users of Trendspider to do so on their platform.

In addition to the Trendspider partnership, we are hoping to ultimately automate the entire process with a bot we offer straight from our site, but at this time, the project is only in infancy and not ready to be shared with our user base. Users can follow this project once we announce it officially towards the end of 2020.

At this time, to maximize your time spent on setting or changing alerts, automating your trading, or just adding more value to MarketGod, we recommend the following tools.

* [Autoview \(Google Chrome Extension\)](https://marketgodx.com/autoview-chrome-817b5)
* [Quick Alerts \(Google Chrome Extension\)](https://marketgodx.com/profitview-chrome-176c6)
* [Goat Alerts for Tradingview](https://marketgodx.com/goat-alerts-cc2c9)
* [Profitview for Tradingview](https://marketgodx.com/profitview-chrome-45e7a)
* [TV-Hub Alerts, Backtesting, Automation & More](https://marketgodx.com/hub-automate-7c825)

_If you'd like to have a tool added to this list, let us know via email at_ [_admin@MarketGod.i_](mailto:admin@marketgod.io)_o_

