## What is Sig Companion?

Let's start with what it's not: it is not intended to compete with or replace the official MySigen app. Instead, it aims to do one thing well - provide a dashboard that clearly shows what you need to know about your energy system, in a form that can be seen from halfway across a room on a device left running 24x7.

## What is the origin story?

My first experience with energy storage was when I had a Tesla Powerwall 2 installed in 2017. Tesla had a great app (for the time), but it was not a good always-on monitoring dashboard. So I built the [Powerwall Companion](https://github.com/tomhollander/PowerwallCompanion) app to solve this, and I've been maintaining and enhancing this app for almost a decade. 

In 2026 I upgraded to a Sigenergy Sigenstor system, and saw that while the MySigen app provides much more useful and detailed data compared to Tesla, it suffers from the exact same limitations. So I ported the app to work with Sigenergy, taking into consideration everything I've learned from my time building Powerwall Companion. 

## What platforms does it run on?

Sig Companion is a .NET app using Avalonia UI for its user interface. This might not mean much to many of you, but it is a cross-platform technology allowing the application to run on a wide variety of platforms. However there is some effort involved in testing, packaging and releasing for each platform. For now I've only made a Store release for Android, but more platforms will be coming soon. 

## Why doesn't the data refresh more often?

Sig Companion uses Signergy's official cloud API to retrieve data. Signenergy has implemented rate limiting on this API, only allowing most data to be accessed once every 5 minutes. This is an API limitation and not something I (or anybody outside Sigenergy) can change.

However Sigenstor systems also include a local API called "modbus" which provides realtime data about your system. Once enabled on your system, you can configure Sig Companion to use this interface and the data will refresh every 10 seconds. For details see [Modbus Information](/tomhollander/SigCompanion/wiki/Modbus-Information)

## Is it really free? What's the catch?

Yes it is (with one platform exception, described below)! I enjoy building apps as a hobby, and I have a real job that pays the bills, so I've chosen to make the app available as broadly as possible with no attempts to monetise it. 

The exception is the iOS version. Apple imposes significant costs to develop for their ecosystem, making it infeasible to provide apps for free. However rather than filling the app with ads or charging ongoing subscriptions, I've chosen to charge a small one-time cost for iOS users, which contributes to the platform development costs. 

Regardless of what platform you use, if you love the app and want to show your appreciation, donations of any size are accepted at my [Ko-Fi page](https://ko-fi.com/tomhollander).

## What's the roadmap? How can I provide feedback?

I have a number of enhancements planned, but in general the roadmap of the app is driven by feedback from users. If you have any suggestions, please reach out on social media or create an issue in this Github repo.
