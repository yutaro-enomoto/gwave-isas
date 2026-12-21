---
title: Advanced Optical System
---

# Advanced Optical System — 先進的な光学系

Space interferometers exchange laser beams between spacecraft separated by 100 m to as much as 1000 km. Their optics must work under conditions very different from those on the ground: the beam spreads by diffraction over long distances, and the attitude of the partner spacecraft is not precisely known, especially before the link is established. We study both optical systems that handle these space-specific conditions and optical systems that let us verify them on the ground.

Testing intersatellite optics on the ground requires reproducing long-distance propagation, yet building long vacuum tubes to avoid atmospheric turbulence is impractical. We have therefore proposed the Range Emulator, an optical system that reproduces the behavior of a Gaussian beam after long-distance propagation within a compact apparatus. We showed that three lenses is the minimum required, and quantified the trade-off between compactness and manufacturing precision.

For the ultra-precision formation-flying mission SILVIA, we are developing a telescope with a coaxial retroreflector. A cat's-eye retroreflector made of a lens and a curved mirror returns a laser beam entering its optical center parallel to, and coaxial with, the original optical axis. This allows the return beam to be acquired regardless of the partner spacecraft's attitude, while preserving the spatial overlap needed for Michelson interference. Mode matching that places the beam waist midway between the spacecraft further suppresses aperture loss at both telescopes. We have built a breadboard model for ground demonstration and are evaluating its performance.

We believe the concept of coaxial optics can also be extended to keeping beams pointed in long-baseline interferometers such as DECIGO. We are also exploring the possibility of replacing parts of these optical systems with photonic integrated circuits (PICs), toward more compact and robust optics for space.

宇宙干渉計では、100 mから1000 kmにもおよぶ距離を隔てた衛星の間でレーザー光をやりとりします。そこで使う光学系は、地上とは大きく異なる条件のもとで働かなければなりません。長い距離を伝搬するあいだにビームは回折で広がり、相手衛星の姿勢も、とくにリンクを確立する前は正確にはわかりません。私たちは、こうした宇宙特有の条件に対応する光学系と、それを地上で検証するための光学系の両方を研究しています。

衛星間の光学系を地上で試験するには、長距離の伝搬を再現する必要があります。しかし、大気の揺らぎを避けるために長い真空ダクトを用意するのは現実的ではありません。そこで私たちは、長距離を伝搬したガウスビームの振る舞いをコンパクトな装置の中で再現する光学系「レンジエミュレータ」を提案しました。必要なレンズの最小枚数が3枚であることを示し、装置の小ささと製作精度とのトレードオフを定量化しています。

超精密編隊飛行実証ミッションSILVIAに向けては、同軸型のレトロリフレクターを備えた望遠鏡光学系を開発しています。レンズと曲率鏡からなるキャッツアイ型のレトロリフレクターは、光学中心に入射したレーザー光を、元の光軸と平行かつ同軸に送り返します。これにより、相手衛星の姿勢によらず返送光を得られると同時に、マイケルソン干渉に必要なビームの空間的な重なりも確保できます。さらに、衛星間の中点にビームウエストを置くモードマッチングによって、両衛星の望遠鏡開口での損失を抑えます。現在は、地上実証用のブレッドボードモデルを構築し、評価を進めています。

こうした同軸光学系の考え方は、DECIGOのような長基線の干渉計でビームの向きを保つ技術にも応用できると考えています。また、光学系の一部を光集積回路(photonic integrated circuit, PIC)に置き換え、より小型で堅牢な宇宙用光学系を実現する可能性も探っています。

{%
  include figure.html
  image="images/range-emulator-figure.png"
  caption="Range Emulator"
  width="400px"
%}

## Related publications — 関連論文

{% include citation.html lookup="doi:10.1364/josaa.595912" %}
{% include citation.html lookup="doi:10.1117/12.3102686" %}
