---
title: Inertial Reference Sensor
---

# Inertial Reference Sensor — 慣性基準センサー

In a space gravitational-wave telescope, test masses float freely inside the spacecraft, following only gravity, and laser interferometers measure the changes in distance between them. The spacecraft itself is pushed by disturbances such as solar radiation pressure, so it must continuously monitor its position relative to the test mass and follow it, a technique known as drag-free control. The inertial reference sensor consists of sensors that read out the position of the test mass and actuators that apply minimal forces to it. It serves as the reference point of the telescope.

We are developing electrostatic sensors and actuators, in which electrodes surrounding the test mass read out its position through capacitance and control it with electrostatic forces. In the deci-hertz band, the sensor must not only read the test mass precisely but also avoid disturbing it, because any noisy force from the electrodes directly limits the sensitivity of the telescope. We therefore aim for designs that achieve both low readout noise and low force noise.

Equally important is how to verify such performance. The intrinsic noise of a sensor is difficult to separate from the motion it measures. Three-channel correlation analysis, originally developed for seismometers, addresses this by comparing three sensors that observe the same signal. We have proposed and demonstrated an extension of this technique, extended multi-channel correlation, toward a reliable way to verify the performance of inertial reference sensors on the ground.

宇宙重力波望遠鏡では、衛星の中に浮かべた試験質量(テストマス)が重力だけに従って運動し、その間の距離の変化をレーザー干渉計で測ります。衛星そのものは太陽光の放射圧などの外乱を受けるため、試験質量との相対位置を常に監視し、衛星のほうを試験質量に追従させる必要があります。この技術をドラッグフリー制御(drag-free control)と呼びます。慣性基準センサーは、試験質量の位置を読み取るセンサーと、試験質量に必要最小限の力を加えるアクチュエータからなり、いわば望遠鏡の「基準点」です。

私たちは、静電センサー・アクチュエータを開発しています。試験質量を囲む電極で、静電容量を通して位置を読み取り、静電気力で試験質量を制御する方式です。デシヘルツ帯の観測では、試験質量を精密に読み取るだけでなく、試験質量を乱さないことも欠かせません。電極が及ぼすわずかな力の揺らぎが、そのまま望遠鏡の感度を制限するからです。そこで、読み取り雑音と力の雑音をともに小さくする設計を目指しています。

同じくらい重要なのが、その性能をどう検証するかです。センサー自身の雑音は、センサーが測っている運動と切り分けるのが困難です。地震計のために開発された3チャンネル相関法(three-channel correlation analysis)は、同じ信号を観測する3台のセンサーを比較することで、この問題を解決します。私たちはこの手法を拡張した extended multi-channel correlation を提案・実証し、慣性基準センサーの性能を地上で確かに検証する方法の確立を目指しています。

{% include figure.html image="images/sorac_test.jpg" caption="Control test setup for electrostatic actuators." width="400px" %}

## References — 参考文献

{% include citation.html
  title="Three-channel correlation analysis: a new technique to measure instrumental noise of digitizers and seismic sensors"
  authors="R. Sleeman, A. van Wettum, J. Trampert"
  publisher="Bulletin of the Seismological Society of America 96, 258–271"
  date="2006"
%}
