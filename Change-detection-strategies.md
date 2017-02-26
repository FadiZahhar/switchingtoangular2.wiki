you can find the code in // ch4/ts/change_detection_strategy_broken/app.ts

The change detection strategies that Angular 2 provides are: CheckOnce, Checked,
CheckAlways, Detached, Default, and OnPush. We will describe how we can
take advantage of OnPush in detail, since it is very powerful when working with
immutable data. Before taking a deep dive into OnPush, let's briefly describe the
other strategies.